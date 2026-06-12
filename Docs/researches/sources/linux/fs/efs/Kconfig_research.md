# Research: sources/linux/fs/efs/Kconfig

## Purpose
This Kconfig entry defines optional support for the SGI IRIX EFS read-only filesystem.

## Important APIs/Data Structures
The configuration symbol is `EFS_FS`. It is tristate, depends on `BLOCK`, selects `BUFFER_HEAD`, and describes the output module name `efs`.

## Control Flow
There is no runtime control flow. During configuration, selecting `EFS_FS` causes Kbuild to compile the EFS filesystem objects as built-in code or as a loadable module.

## Dependencies
Explicit dependencies are block-device support and buffer-head support, matching the implementation's use of 512-byte block reads and `sb_bread`.

## Integration Points
`fs/efs/Makefile` consumes `CONFIG_EFS_FS` and links the EFS superblock, inode, name lookup, directory, file, and symlink code into one target.

## Risks
The help text emphasizes read-only behavior. Enabling this code for untrusted historical filesystem images still exposes old on-disk parsing paths, so the implementation's validation checks matter even though it cannot write.

## Test/Build Signals
Build signals are `CONFIG_EFS_FS=y`, `m`, or unset. A module build should produce `efs.ko`, and the option should disappear or fail if `CONFIG_BLOCK` is unavailable.
