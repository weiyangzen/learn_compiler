# Research: sources/linux/fs/ntfs3/Kconfig

## Purpose
This file defines kernel configuration options for the `ntfs3` filesystem driver, including the base read-write driver and optional feature gates.

## Important APIs/Data Structures
The main symbol is `NTFS3_FS`, a tristate that enables the filesystem type and module. Feature symbols are `NTFS3_64BIT_CLUSTER`, `NTFS3_LZX_XPRESS`, and `NTFS3_FS_POSIX_ACL`.

## Control Flow
Kconfig selection starts with `NTFS3_FS`. Enabling it selects `BUFFER_HEAD`, `NLS`, and `LEGACY_DIRECT_IO`, and exposes dependent feature options. `NTFS3_64BIT_CLUSTER` is limited to 64-bit kernels. `NTFS3_LZX_XPRESS` gates external compression readers. `NTFS3_FS_POSIX_ACL` selects `FS_POSIX_ACL`.

## Dependencies
The file depends on Kconfig expressions and interacts with the older `NTFS_FS` option through `depends on !NTFS_FS || m`, allowing coexistence only when the legacy driver is modular or disabled.

## Integration Points
`Makefile` consumes these symbols to build `ntfs3.o` and optional decompression objects. Source files use the symbols for conditional compilation, such as external compression support and ACL behavior.

## Risks
Configuration choices affect on-disk compatibility. The 64-bit cluster option warns that Windows cannot mount such volumes. Disabling LZX/XPRESS support can make externally compressed files unreadable even though the filesystem driver builds. ACL support is Linux-specific and ignored by Windows.

## Test/Build Signals
Build matrix checks should cover `NTFS3_FS=y`, `NTFS3_FS=m`, optional LZX/XPRESS on/off, ACL on/off, and 64-bit-cluster availability on 64-bit versus 32-bit architectures. Runtime signals include mounting as filesystem type `ntfs3` and module name `ntfs3`.
