# Research: sources/linux/security/Kconfig

## Purpose

`security/Kconfig` is the top-level Linux security configuration menu. It enables the LSM framework, securityfs, security hook families, default LSM ordering, hardening submenus, and individual security modules including AppArmor.

## Important APIs and Data Structures

- Core symbols include `SECURITY`, `HAS_SECURITY_AUDIT`, `SECURITYFS`, `SECURITY_NETWORK`, `SECURITY_INFINIBAND`, `SECURITY_NETWORK_XFRM`, and `SECURITY_PATH`.
- User-facing policy choices include `SECURITY_DMESG_RESTRICT`, `/proc/pid/mem` override policy, `MSEAL_SYSTEM_MAPPINGS`, `STATIC_USERMODEHELPER`, and `LSM_MMAP_MIN_ADDR`.
- The legacy default LSM choice sets `DEFAULT_SECURITY_*` symbols used to derive the `LSM` string default.
- `LSM` is a comma-separated initialization-order list of enabled modules.
- The file sources individual module Kconfigs and `security/Kconfig.hardening`.

## Control Flow

Kconfig evaluation enters `menu "Security options"`, sources key management first, defines generic security and hook symbols, then sources LSM-specific submenus. The legacy default-security choice influences `CONFIG_LSM` defaults, but the help text states that `CONFIG_LSM` overrides it. The file ends by exposing commoncap KUnit tests and the hardening submenu.

## Dependencies

Dependencies are primarily Kconfig symbols: `SYSFS`, `MULTIUSER`, `AUDIT`, `INFINIBAND`, `XFRM`, `HAVE_INTEL_TXT`, `SECURITY_SELINUX`, `ARCH_SUPPORTS_MSEAL_SYSTEM_MAPPINGS`, `CHECKPOINT_RESTORE`, `KUNIT`, and `USER_NS`. It also depends on the presence of sourced Kconfig files for SELinux, Smack, TOMOYO, AppArmor, LoadPin, Yama, SafeSetID, Lockdown, Landlock, IPE, and integrity.

## Integration Points

This file controls whether security objects are built by `security/Makefile` and which LSMs initialize at boot. `SECURITYFS` enables filesystem interfaces used by modules such as AppArmor. Network/path hook symbols determine which hook families are available to LSM implementations.

## Risks

Changing defaults can silently alter deployed LSM ordering or enable/disable enforcement surfaces. Some options intentionally break compatibility, such as `MSEAL_SYSTEM_MAPPINGS` with checkpoint/restore-style software. `LSM_MMAP_MIN_ADDR` depends on SELinux and architecture constraints. The legacy default choice is retained for config migration and should not be treated as the final LSM ordering mechanism.

## Test and Build Signals

Build signals include correct `make *config` visibility, expected `.config` defaults for `CONFIG_SECURITY`, `CONFIG_SECURITYFS`, and `CONFIG_LSM`, and successful builds with different LSM combinations. Runtime signals include selected LSMs appearing in the configured order and securityfs/module-specific interfaces being present only when enabled.
