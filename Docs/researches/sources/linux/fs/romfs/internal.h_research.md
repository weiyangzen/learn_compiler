# Research: sources/linux/fs/romfs/internal.h

## Purpose
This header defines private ROMFS structures and function declarations shared by ROMFS implementation files.

## Important APIs and Data Structures
- `struct romfs_inode_info` embeds `struct inode` and stores `i_metasize` plus `i_dataoffset` for ROMFS file metadata/data layout.
- `romfs_maxsize()` returns the filesystem image size stored in `sb->s_fs_info`.
- `ROMFS_I()` converts a VFS inode to the containing ROMFS inode.
- `romfs_ro_fops` is either declared as NOMMU MTD-specific file operations or aliased to `generic_ro_fops`.
- `romfs_dev_read()`, `romfs_dev_strnlen()`, and `romfs_dev_strcmp()` declare storage access helpers from `storage.c`.

## Control Flow
The header has compile-time flow around `CONFIG_MMU` and `CONFIG_ROMFS_ON_MTD`. On NOMMU MTD builds, it expects `mmap-nommu.c` to provide `romfs_ro_fops`; otherwise it maps `romfs_ro_fops` to generic read-only operations. Storage helper declarations are unconditional because `storage.c` dispatches internally to whatever backend was compiled.

## Dependencies
It includes `<linux/romfs_fs.h>` for ROMFS constants and VFS-facing definitions, and it depends on `struct super_block`, `struct inode`, and file-operation types through included kernel headers. The conditional `romfs_ro_fops` path depends on the Makefile adding `mmap-nommu.o` for matching builds.

## Integration Points
`storage.c` implements the declared storage helpers. `mmap-nommu.c` implements `romfs_ro_fops` when NOMMU MTD direct mapping is enabled. Superblock and inode code outside this work item use `romfs_inode_info`, `ROMFS_I()`, and `romfs_maxsize()` to locate file data and constrain reads to the image size.

## Risks
`sb->s_fs_info` is cast through integer-sized pointer storage, so mount code must initialize it consistently with the ROMFS image limit. Incorrect `i_dataoffset` or `i_metasize` values would break data reads and NOMMU mappings. The conditional `romfs_ro_fops` declaration must stay synchronized with Kconfig and Makefile logic.

## Test and Build Signals
Build signals include successful ROMFS builds for MMU, NOMMU block, NOMMU MTD, and both-backend configurations. Runtime tests should mount ROMFS images, read files, compare names through directory lookup, and on NOMMU MTD verify that `romfs_ro_fops` comes from `mmap-nommu.c` rather than generic operations.
