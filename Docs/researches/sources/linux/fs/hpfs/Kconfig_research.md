# Research: sources/linux/fs/hpfs/Kconfig

## Purpose
This Kconfig entry exposes Linux support for the OS/2 HPFS filesystem as a selectable tristate option.

## Important APIs and Data Structures
`config HPFS_FS` is a tristate option named "OS/2 HPFS file system support". It depends on `BLOCK`, selects `BUFFER_HEAD` and `FS_IOMAP`, and documents that the module name is `hpfs`.

## Control Flow
During kernel configuration, enabling this option makes the HPFS Makefile build the filesystem objects. Selecting it as built-in links HPFS into the kernel; selecting module builds `hpfs.ko`; leaving it disabled omits the filesystem.

## Dependencies
The option depends on block-device support because HPFS is a disk filesystem. It selects buffer heads for sector mapping and FS iomap support for file extent reporting.

## Integration Points
The Makefile keys off `CONFIG_HPFS_FS`. Source files in this directory rely on buffer-head helpers, block-device synchronization, and iomap-based fiemap support selected here.

## Risks
The help text promises read/write access to HPFS partitions, so build dependencies must cover both read and write paths. Missing selected dependencies would surface as compile failures in `buffer.c`, `file.c`, or superblock code outside this work item.

## Test and Build Signals
Build signals include `CONFIG_HPFS_FS=y` and `CONFIG_HPFS_FS=m` builds. Runtime signals include mounting HPFS block devices and using read/write operations, with module builds producing a loadable `hpfs` module.
