# Research: sources/linux/security/selinux/Kconfig

## Purpose

This Kconfig file defines build-time configuration options for SELinux support in the kernel. It controls whether SELinux is compiled, whether it can be disabled at boot, whether development/permissive-mode support is enabled, and several tunables for SELinux cache sizing, statistics, and debugging.

## Important APIs/data structures

This file does not define C APIs or runtime data structures. Its important symbols are configuration values consumed by SELinux and security build logic:

- `CONFIG_SECURITY_SELINUX` enables SELinux and depends on `SECURITY_NETWORK`, `AUDIT`, `NET`, and `INET`; it selects `NETWORK_SECMARK`.
- `CONFIG_SECURITY_SELINUX_BOOTPARAM` enables the `selinux=` boot parameter.
- `CONFIG_SECURITY_SELINUX_DEVELOP` enables development support and default permissive behavior unless enforcing is requested at boot.
- `CONFIG_SECURITY_SELINUX_AVC_STATS` enables AVC statistics visible through selinuxfs.
- `CONFIG_SECURITY_SELINUX_SIDTAB_HASH_BITS` configures SID table hash bucket count as a power of two.
- `CONFIG_SECURITY_SELINUX_SID2STR_CACHE_SIZE` controls the SID-to-context string cache size.
- `CONFIG_SECURITY_SELINUX_AVC_HASH_BITS` configures AVC hash bucket count as a power of two.
- `CONFIG_SECURITY_SELINUX_DEBUG` enables SELinux kernel debugging support.

## Control flow

The dependency flow is declarative. Selecting `SECURITY_SELINUX` is the root condition for every other option in the file. Once selected, suboptions become available and feed compile-time constants or conditional compilation in SELinux source files.

`SECURITY_SELINUX_BOOTPARAM` affects boot-time control by enabling the `selinux=0` kernel command-line path. `SECURITY_SELINUX_DEVELOP` changes the default runtime mode behavior described in the help text: development builds start permissive unless `enforcing=1` is passed. Cache sizing options flow into constants used by SELinux tables and caches.

## Dependencies

The top-level SELinux option depends on networking and audit infrastructure: `SECURITY_NETWORK`, `AUDIT`, `NET`, and `INET`. It also selects `NETWORK_SECMARK`, making network packet security marking available when SELinux is enabled.

All other options depend directly on `SECURITY_SELINUX`, so none of the SELinux-specific tunables are meaningful unless SELinux support itself is compiled.

## Integration points

The configuration symbols integrate with the SELinux Makefile and C sources:

- `CONFIG_SECURITY_SELINUX` controls whether `security/selinux/` contributes `selinux.o`.
- `CONFIG_SECURITY_SELINUX_DEBUG` adds `-DDEBUG` in the SELinux Makefile.
- `CONFIG_SECURITY_SELINUX_AVC_STATS` controls per-CPU AVC statistics code in `avc.c`.
- `CONFIG_SECURITY_SELINUX_AVC_HASH_BITS` determines AVC hash table slot count in `avc.c`.
- SID table and SID-to-string cache options are consumed by SELinux security-server code outside this file's contents.

It also integrates with user-visible kernel interfaces described in help text, including `/sys/fs/selinux/enforce`, `/sys/fs/selinux/avc/cache_stats`, and `/sys/fs/selinux/ss/sidtab_hash_stats`.

## Risks

The dependency set is security-sensitive. Removing audit or network prerequisites could produce incomplete SELinux behavior or broken builds. Cache sizing ranges also matter: values outside expected ranges could waste memory or degrade lookup performance.

Defaults affect operational posture. `SECURITY_SELINUX_DEVELOP` defaults to yes and permits permissive-mode operation as described, which is appropriate for development but significant for production hardening. `SECURITY_SELINUX_BOOTPARAM` allows SELinux to be disabled at boot if enabled.

## Test/build signals

Build signals include successful configuration and compilation with `SECURITY_SELINUX=n` and `SECURITY_SELINUX=y`, plus combinations of debug, AVC stats, and different AVC/SID hash sizes inside the declared ranges.

Runtime signals include expected presence or absence of SELinux boot parameters and selinuxfs files, correct AVC statistics behavior when enabled, dynamic debug output availability when debug support is compiled, and stable boot behavior in enforcing and permissive configurations.
