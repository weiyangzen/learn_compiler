# Research: sources/linux/fs/exfat/exfat_fs.h

## Purpose

`exfat_fs.h` is the internal exFAT filesystem contract. It defines in-memory superblock/inode structures, directory and name helper structures, conversion macros, type constants, inline helpers, logging/error macros, and function prototypes shared by the exFAT implementation.

## Important APIs/data structures

- Core structures: `exfat_sb_info`, `exfat_inode_info`, `exfat_mount_options`, `exfat_chain`, `exfat_hint`, `exfat_hint_femp`, `exfat_entry_set_cache`, `exfat_dir_entry`, `exfat_uni_name`, and `exfat_dentry_namebuf`.
- Core inline APIs: `EXFAT_SB()`, `EXFAT_I()`, `exfat_forced_shutdown()`, `exfat_make_mode()`, `exfat_make_attr()`, `exfat_save_attr()`, cluster/sector conversions, `is_valid_cluster()`, `exfat_ondisk_size()`, `exfat_cluster_walk()`, and `exfat_chain_advance()`.
- Constants cover entry-set layout (`ES_IDX_*`, `ES_MAX_ENTRY_NUM`), in-memory type classifications (`TYPE_*`), name limits, bitmap/FAT offset formulas, hash table size, and forced-shutdown flags.
- Prototypes connect `fatent.c`, `balloc.c`, `file.c`, `namei.c`, `cache.c`, `dir.c`, `inode.c`, `nls.c`, and `misc.c`.

## Control flow

As a header, this file has no standalone runtime flow. Its inline helpers participate in nearly every exFAT path: block mapping uses cluster/sector macros, permission code uses mode/attribute conversion, lookup uses entry-set and hint structures, allocation uses bitmap/FAT offset helpers, and shutdown/error paths use flags and logging macros.

## Dependencies

It includes core VFS, ratelimit, NLS, block-device, backing-device, and UAPI exFAT headers. It also depends conceptually on raw on-disk constants from `exfat_raw.h`, which implementation files include alongside this header.

## Integration points

This header is the shared ABI inside the exFAT module. It exposes VFS operation tables (`exfat_file_operations`, `exfat_dir_operations`, `exfat_file_inode_operations`, `exfat_dir_inode_operations`, dentry ops), mount/superblock helpers, and all cross-file function declarations.

## Risks

Changing structure fields affects all exFAT implementation files and may break initialization, locking, or writeback assumptions. Arithmetic macros rely on power-of-two block/cluster sizes and valid geometry. `exfat_cluster_walk()` treats `ALLOC_NO_FAT_CHAIN` as arithmetic cluster advancement, so callers must keep flags accurate. Attribute-to-mode conversion carries Windows/read-only semantics that can surprise POSIX permission paths.

## Test/build signals

Build failures in any exFAT object are likely when prototypes, structure fields, or constants change. Runtime smoke tests should cover mount, lookup, create, read/write, truncate, rename, volume label, FITRIM, charset conversion, and forced shutdown because all use this shared contract.
