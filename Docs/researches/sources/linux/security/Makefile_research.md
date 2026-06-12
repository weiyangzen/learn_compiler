# Research: sources/linux/security/Makefile

## Purpose

`security/Makefile` wires security subsystem objects and LSM subdirectories into the kernel build according to Kconfig symbols. It always builds common capability support and conditionally includes framework, filesystem, module, cgroup, BPF, and integrity components.

## Important APIs and Data Structures

- `obj-y += commoncap.o` always includes default Linux capability logic.
- `obj-$(CONFIG_SECURITY)` adds `lsm_syscalls.o`, `security.o`, `lsm_notifier.o`, and `lsm_init.o`.
- `obj-$(CONFIG_SECURITYFS)` adds `inode.o` for securityfs.
- LSM directory entries include SELinux, Smack, TOMOYO, AppArmor, Yama, LoadPin, SafeSetID, Lockdown, Landlock, IPE, and BPF LSM.
- Other security-related entries include `min_addr.o`, `lsm_audit.o`, `device_cgroup.o`, and `integrity/`.

## Control Flow

Kbuild expands each `obj-$(CONFIG_...)` assignment according to the final `.config`. Enabled symbols add object files or descend into subdirectories. The resulting objects are linked into the built-in kernel image or modules according to normal Kbuild behavior.

## Dependencies

This file depends on symbols defined in `security/Kconfig` and other subsystem Kconfigs: `CONFIG_KEYS`, `CONFIG_SECURITY`, `CONFIG_MMU`, `CONFIG_SECURITYFS`, LSM-specific symbols, `CONFIG_HAS_SECURITY_AUDIT`, `CONFIG_CGROUPS`, `CONFIG_BPF_LSM`, and `CONFIG_INTEGRITY`.

## Integration Points

It is the build counterpart to the security Kconfig tree. Selecting `CONFIG_SECURITY_APPARMOR`, for example, causes Kbuild to descend into `security/apparmor/Makefile`. `CONFIG_SECURITYFS` controls the generic securityfs implementation used by AppArmor and other modules.

## Risks

Incorrect object gating can produce unresolved symbols, missing LSM hooks, or unexpectedly built code. The unconditional capability object is intentional; making it conditional would affect baseline DAC/capability semantics. Directory ordering can matter for link-time initialization sections and should be kept consistent with LSM framework expectations.

## Test and Build Signals

Signals include successful builds for `CONFIG_SECURITY=n`, `CONFIG_SECURITY=y` with no major LSM, and combinations of each LSM. Link errors, missing securityfs symbols, or absent runtime LSM registration usually indicate Kconfig/Makefile mismatch.
