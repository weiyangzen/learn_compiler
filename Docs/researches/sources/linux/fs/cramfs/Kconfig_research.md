# Research: sources/linux/fs/cramfs/Kconfig

## Purpose
This Kconfig file defines options for the Compressed ROM filesystem, including block-device support and directly mapped MTD support.

## Important APIs/Data Structures
- `CONFIG_CRAMFS` is the main tristate option and selects `ZLIB_INFLATE`.
- `CONFIG_CRAMFS_BLOCKDEV` enables mounting CramFS images over regular block devices.
- `CONFIG_CRAMFS_MTD` enables direct physical memory mapping of MTD-backed images.

## Control Flow
There is no runtime control flow. The options select which mount/read paths compile in `inode.c`: block-device reading, MTD direct access, or both.

## Dependencies
`CONFIG_CRAMFS_BLOCKDEV` depends on `CRAMFS && BLOCK`. `CONFIG_CRAMFS_MTD` depends on `CRAMFS && CRAMFS <= MTD`, and defaults to enabled when block-device support is not selected.

## Integration Points
The selected symbols control conditional code in `fs/cramfs/inode.c`, while the main option controls `fs/cramfs/Makefile`.

## Risks
The help text highlights deliberate filesystem limitations: read-only, small image/file size limits, no hard links, limited uid/gid, and no timestamps. Users expecting writable or feature-rich compressed filesystems should choose another filesystem.

## Test/Build Signals
Build combinations should cover `CRAMFS=y/m`, block-device-only, MTD-only, and both. Runtime validation should mount known-good cramfs images from block devices and, when available, direct-mapped MTD partitions.
