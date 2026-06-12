# Research: sources/linux/fs/erofs/internal.h

## Purpose
This header defines EROFS in-memory superblock, inode, device, mapping, fscache, decompression, and feature infrastructure shared across the filesystem implementation.

## Important APIs/Data Structures
Key structures include `struct erofs_sb_info`, `struct erofs_inode`, `struct erofs_device_info`, `struct erofs_dev_context`, `struct erofs_buf`, `struct erofs_map_blocks`, `struct erofs_map_dev`, `struct erofs_domain`, and `struct erofs_fscache`. It declares VFS operation tables, mapping helpers, metadata read helpers, inode lookup, stat/ioctl helpers, fscache/fileio hooks, shrinker and decompression hooks, and page-cache sharing hooks.

## Control Flow
The header has inline control helpers for block/offset conversions, feature-bit checks, NID-to-inode-number conversion including metabox handling, metadata location computation, folio allocation without reclaim, fileio/fscache mode detection, and `erofs_get_aops` dispatch. `erofs_get_aops` selects compressed, fscache, fileio, or normal address-space operations based on inode datalayout and superblock mode.

## Dependencies
It depends on core VFS, DAX, dcache, MM, BIO, iomap, magic constants, allocation APIs, and EROFS on-disk definitions from `erofs_fs.h`.

## Integration Points
All listed EROFS source files include this header. It is the main cross-file contract connecting superblock mount state, inode parsing, data mapping, decompression, fscache, fileio, and page-cache sharing.

## Risks
Because this file mixes feature stubs and real prototypes, conditional compilation mismatches can hide missing functionality until runtime. Address-space operation selection must account for compressed data before fscache/fileio. Metabox NID and inode number transformations can affect cache aliasing and userspace-visible inode numbers.

## Test/Build Signals
Signals include successful builds across feature combinations, correct aops selection in mounted images, correct NID-to-ino conversion for metabox and non-metabox images, and no unresolved symbols when optional fscache, fileio, zip, or ishare features are disabled.
