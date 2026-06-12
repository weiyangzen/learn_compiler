# Research: sources/linux/fs/freevxfs/vxfs_subr.c

## Purpose
This file provides shared FreeVxFS page-cache, buffer-cache, and block-mapping helpers. It supplies the normal address-space operations for non-immediate inode data.

## Important APIs/Data Structures
The exported operation table is `vxfs_aops`. Important helpers are `vxfs_get_page()`, `vxfs_put_page()`, and `vxfs_bread()`. Internal helpers are `vxfs_getblk()`, `vxfs_read_folio()`, and `vxfs_bmap()`.

## Control Flow
`vxfs_get_page()` reads a page from an address space with `read_mapping_page()` and maps it with `kmap()`. `vxfs_put_page()` unmaps and releases it. `vxfs_bread()` maps a logical inode block through `vxfs_bmap1()` and reads the physical block with `sb_bread()`.

For VFS page reads, `vxfs_read_folio()` delegates to `block_read_full_folio()` with `vxfs_getblk()`. `vxfs_getblk()` maps logical to physical blocks and fills a buffer head or returns `-EIO`. `vxfs_bmap()` exposes generic block bmap support via `generic_block_bmap()`.

## Dependencies
Dependencies include VxFS block mapping from `vxfs_bmap.c`, buffer-head APIs, page-cache APIs, `block_read_full_folio()`, and generic block bmap support.

## Integration Points
`vxfs_inode.c` assigns `vxfs_aops` to regular files, directories, non-immediate symlinks, and mount metadata inodes. `vxfs_lookup.c` and `vxfs_fshead.c` consume page and buffer helpers.

## Risks
Mapping failure returns `-EIO` for page reads and may turn missing or malformed extents into read failures. `vxfs_get_page()` uses `kmap()`/`kunmap()` style mapping, so callers must always pair with `vxfs_put_page()`.

## Test/Build Signals
Runtime signals include successful file reads through page cache, successful metadata block reads through `vxfs_bread()`, and visible I/O errors when `vxfs_bmap1()` returns zero for a requested logical block.
