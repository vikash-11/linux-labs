# Polkit Authentication Dialog Flashing & Closing on Kali Linux

**Category:** Authentication / System Permissions  
**OS:** Kali Linux (Rolling)  
**Date:** April 2026  
**Status:** Resolved

---

## Problem

Every time a GUI application required root authentication, the polkit
dialog box would flash open and close within a second without accepting
any password input. This happened system-wide — not just one app.

**Affected apps:** Ettercap, GParted, any pkexec-based GUI tool

---

## Symptoms

- Polkit authentication box opens and closes instantly
- No time to enter password
- Terminal error:

```
Error executing command as another user: Not authorized
This incident has been reported.
```

---

## Diagnosis

### Step 1 — Check polkit logs

```bash
sudo journalctl -u polkit -n 50 --no-pager
```

Finding: Every attempt showed FAILED — meaning password was being rejected instantly.

```
Operator of unix-session:2 FAILED to authenticate to gain authorization
for action org.pkexec.ettercap for unix-process:5417
```

---

### Step 2 — Check which auth agent is running

```bash
ps aux | grep -i "polkit\|auth-agent" | grep -v grep
```

Finding: MATE auth agent was running on an XFCE desktop — wrong agent for
the desktop environment, causing the dialog to malfunction.

```
/usr/libexec/polkit-mate-authentication-agent-1
```

---

### Step 3 — Install correct auth agent

```bash
sudo apt install lxpolkit -y
pkill -f polkit-mate-authentication-agent-1
export DISPLAY=:0
lxpolkit &
```

Finding: Dialog now stayed open but showed two new errors:
- Authentication failed! Wrong password?
- Incorrect permissions on /usr/lib/polkit-1/polkit-agent-helper-1 (needs to be setuid root)

---

### Step 4 — Check file permissions

```bash
ls -la /usr/lib/polkit-1/polkit-agent-helper-1
```

Finding:

```
-rwxr-xr-x root root  <- WRONG (missing setuid)
```

Should be:

```
-rwsr-xr-x root root  <- CORRECT (setuid active)
```

---

## Root Cause

The setuid bit was stripped from polkit-agent-helper-1, most likely during
a partial Kali system update. This binary needs to run as root to verify
passwords — without setuid it cannot do that, causing instant authentication
failure.

Two combined issues:
1. Wrong polkit auth agent (MATE instead of XFCE/LX)
2. Missing setuid bit on polkit-agent-helper-1

---

## Fix

### Fix 1 — Restore setuid bit

```bash
sudo chmod 4755 /usr/lib/polkit-1/polkit-agent-helper-1
sudo chmod 4755 /usr/libexec/polkit-agent-helper-1
```

Verify:

```bash
ls -la /usr/lib/polkit-1/polkit-agent-helper-1
# Should show: -rwsr-xr-x root root
```

### Fix 2 — Replace MATE agent with lxpolkit permanently

```bash
sudo apt install lxpolkit -y

mkdir -p ~/.config/autostart
cat > ~/.config/autostart/lxpolkit.desktop << EOF
[Desktop Entry]
Type=Application
Name=LXPolkit Agent
Exec=lxpolkit
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
EOF
```

Reboot and verify:

```bash
ps aux | grep polkit | grep -v grep
# Should show lxpolkit, NOT polkit-mate
```

---

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| setuid bit | Allows binary to run as file owner (root) regardless of who executes it |
| polkit | Linux privilege authorization framework for GUI apps |
| pkexec | CLI tool to execute commands via polkit |
| auth agent | GUI component that shows the password dialog |
| -rwsr-xr-x | The s = setuid is active |
| polkit-agent-helper-1 | Binary that verifies passwords — must be setuid root |

---

## Prevention

```bash
# After every major system update, verify setuid is intact
ls -la /usr/lib/polkit-1/polkit-agent-helper-1

# Save a baseline of all setuid binaries on your system
find /usr /bin /sbin -perm -4000 -type f 2>/dev/null > setuid-baseline.txt
```

---

## Why This Matters in Cybersecurity

- Missing setuid = broken system (this case)
- Extra setuid on wrong binary = privilege escalation vulnerability
- Checking setuid binaries is a standard step in Linux pentesting and CTFs
- Command to find all setuid binaries (used in VAPT):

```bash
find / -perm -4000 -type f 2>/dev/null
```

---

## References

- Polkit Documentation: https://www.freedesktop.org/software/polkit/docs/latest/
- Linux File Permissions: https://linux.die.net/man/1/chmod
- setuid Wikipedia: https://en.wikipedia.org/wiki/Setuid

---

Part of my linux-labs troubleshooting series.
More writeups at: https://github.com/vikash-11/linux-labs
