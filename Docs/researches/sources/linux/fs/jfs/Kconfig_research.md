# Research: sources/linux/fs/jfs/Kconfig

## Purpose
This file declares the Kconfig switches that control whether JFS and optional JFS features are built. It defines the base filesystem option and optional POSIX ACL, security label, debug, and statistics support.

## Important APIs/Data Structures
The relevant configuration symbols are `JFS_FS`, `JFS_POSIX_ACL`, `JFS_SECURITY`, `JFS_DEBUG`, and `JFS_STATISTICS`. `JFS_FS` is tristate and selects `BUFFER_HEAD`, `NLS`, `NLS_UCS2_UTILS`, `CRC32`, and `LEGACY_DIRECT_IO`. `JFS_POSIX_ACL` selects `FS_POSIX_ACL`.

## Control Flow
There is no runtime control flow. Build-time selection starts with `JFS_FS`; all optional JFS symbols depend on it. Enabling ACL, security, debug, or statistics toggles conditional compilation in implementation and header files.

## Dependencies
The base filesystem requires buffer-head support, national-language support, UCS-2 utilities, CRC32, and legacy direct I/O. POSIX ACL support depends on the kernel ACL infrastructure. Security labels depend only on JFS being built, but their runtime purpose is integration with LSMs that store labels in extended attributes.

## Integration Points
The Makefile uses `CONFIG_JFS_FS` to build `jfs.o` and `CONFIG_JFS_POSIX_ACL` to add `acl.o`. Source files use `CONFIG_JFS_DEBUG` and `CONFIG_JFS_STATISTICS` to expose logging/proc behavior, while xattr-related files use `CONFIG_JFS_SECURITY` and ACL guards.

## Risks
Feature combinations can hide code paths: ACL code is excluded unless `JFS_POSIX_ACL` is enabled, debug logging can compile to no-ops, and proc statistics appear only with both procfs and the relevant JFS options. `JFS_FS=m` versus built-in can change module linkage expectations.

## Test/Build Signals
Important build matrix points are `JFS_FS=n`, `m`, and `y`; ACL enabled/disabled; debug enabled/disabled; statistics enabled/disabled; and security labels enabled/disabled. Successful menu configuration should show optional entries only when `JFS_FS` is selected.
