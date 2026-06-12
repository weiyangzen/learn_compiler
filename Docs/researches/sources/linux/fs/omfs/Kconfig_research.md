# Research: sources/linux/fs/omfs/Kconfig

## Purpose
This Kconfig entry defines the build-time option for OMFS, the SonicBlue Optimized MPEG File System used by Rio Karma and ReplayTV devices. It documents the device use case and allows the filesystem to be built in, built as a module, or disabled.

## Important APIs and Data Structures
- `config OMFS_FS` declares the filesystem option.
- The option is `tristate`, so it supports `y`, `m`, or `n`.
- `depends on BLOCK` requires block-device support.
- `select BUFFER_HEAD` and `select CRC_ITU_T` pull in the buffer-head and CRC helpers used by the OMFS implementation.

## Control Flow
- During kernel configuration, enabling `OMFS_FS` makes the OMFS Makefile build the `omfs` object from its component files.
- If selected as a module, the resulting module name is `omfs`.
- If left disabled, none of the OMFS implementation objects are built.

## Dependencies
- The filesystem requires block devices because mounting is done from a block-backed superblock.
- Buffer heads are required for metadata and data block reads/writes throughout the OMFS source files.
- CRC-ITU-T is required by inode checksum generation in `inode.c`.

## Integration Points
- The symbol feeds `sources/linux/fs/omfs/Makefile` through `obj-$(CONFIG_OMFS_FS)`.
- The help text is visible to users configuring filesystems and communicates that support is intended for legacy SonicBlue media devices.

## Risks
- Because `BUFFER_HEAD` and `CRC_ITU_T` are selected rather than depended on, changes to those symbols or APIs can break OMFS builds.
- The help text warns the filesystem is not actually optimized for MPEG despite the name; users might otherwise infer performance characteristics from the name.

## Test and Build Signals
- `CONFIG_OMFS_FS=y` should link OMFS into the kernel image.
- `CONFIG_OMFS_FS=m` should build an `omfs.ko` module.
- `CONFIG_BLOCK=n` should make the option unavailable.
