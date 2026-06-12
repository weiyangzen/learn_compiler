# Research: sources/linux/scripts/selinux/install_policy.sh

## Purpose
`install_policy.sh` installs a generated dummy SELinux policy on a host, setting it as the system's SELinux type in permissive mode and relabeling files.

## Important APIs/Data Structures
The script discovers `setfiles`, `checkpolicy`, and `selinuxenabled`; uses the policy version from `checkpolicy -V`; generates `policy.conf` and `file_contexts` via `mdp -m`; and populates `/etc/selinux/dummy` with contexts, policy, and config files.

## Control Flow
It requires root, verifies required tools, refuses to proceed if SELinux is already enabled, enters `mdp`, generates and compiles policy, creates SELinux configuration directories, backs up existing `/etc/selinux/config`, writes a permissive dummy config, runs `setfiles` for `/` and selected mounted filesystems, and requests autorelabel.

## Dependencies
It depends on root privileges, policycoreutils tools, `checkpolicy`, libselinux utilities, `/proc/$$/mounts`, and the `mdp` binary in the current `mdp` subdirectory.

## Integration Points
This script consumes the dummy policy generator and installs artifacts into the system SELinux configuration tree.

## Risks
It modifies `/etc/selinux`, runs relabeling over filesystems, and writes `/.autorelabel`; it is intentionally system-invasive. The mount parsing command has shell quoting sensitivity and should be handled carefully if changed.

## Test/Build Signals
Successful execution leaves `/etc/selinux/config` with `SELINUXTYPE=dummy`, compiled `policy.$VERS`, file contexts installed, and `setfiles` completed. Failures happen early for non-root, missing tools, or active SELinux.
