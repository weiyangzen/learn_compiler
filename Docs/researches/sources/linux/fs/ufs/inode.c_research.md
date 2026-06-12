# Research: sources/linux/fs/ufs/inode.c

## Purpose
`inode.c` implements UFS inode loading, writeback, block mapping, address-space operations, allocation through direct/indirect trees, eviction, and truncation.

## Important APIs/Data Structures
- `ufs_block_to_path()` maps a logical block to direct, indirect, double-indirect, or triple-indirect offsets.
- `ufs_frag_map()` resolves existing block pointers through UFS1 32-bit or UFS2 64-bit pointer trees.
- `ufs_getfrag_block()` is the `get_block_t` bridge for read/write/page-cache operations.
- `ufs_aops` defines read, write, bmap, dirty, invalidate, and migration address-space operations.
- `ufs_iget()` loads UFS1/UFS2 disk inodes into VFS inodes.
- `ufs_write_inode()`, `ufs_sync_inode()`, and `ufs_evict_inode()` manage writeback and deletion.
- `ufs_truncate_blocks()`, `ufs_truncate()`, and `ufs_setattr()` implement size changes.

## Control Flow
Reads map fragments by computing a path and walking existing direct/indirect pointers under sequence protection. Writes call `ufs_getfrag_block()` with create enabled; it may extend a direct tail, allocate direct fragments, allocate indirect blocks/fragments, mark new buffers, and serialize with `truncate_mutex`.

Inode loading validates inode number, reads the containing inode block, decodes UFS1 or UFS2 fields, initializes timestamps, ownership, block pointers or inline symlink data, sets `i_lastfrag`, and assigns file/dir/symlink/special operations.

Writeback reads the on-disk inode block, updates UFS1 or UFS2 fields, writes block pointers or inline symlink data, zeroes deleted disk inodes, marks the buffer dirty, and optionally syncs. Eviction truncates pages, frees blocks for deleted files/dirs/symlinks, writes the zeroed inode, clears the inode, then frees the inode bitmap.

Truncation ensures the final fragment exists when needed, truncates page cache, frees direct and indirect branches beyond EOF, updates `i_lastfrag`, timestamps, and dirty state.

## Dependencies
This file depends on `balloc.c` for fragment allocation/freeing, `ialloc.c` for inode freeing, `dir.c` for `ufs_prepare_chunk()` consumers and directory operations, UFS endian/utility helpers, buffer-head/page-cache APIs, writeback, VFS inode operations, and sequence locks in `struct ufs_inode_info`.

## Integration Points
`file.c` file operations rely on `ufs_aops` assigned here. Directory functions call `ufs_prepare_chunk()`. Allocation helpers update inode pointers used by this file. UFS superblock code outside this work item calls `ufs_iget()` for root and lookup paths.

## Risks
The direct/indirect tree supports both UFS1 and UFS2 pointer sizes, so pointer conversion and offset math are high risk. Fragment tails make writes and truncation more complex than full-block files. `meta_lock` protects pointer consistency during concurrent reads and writes; `truncate_mutex` serializes allocation/truncation. The writeback path's `sb_bread()` address must match inode-block addressing assumptions.

## Test/Build Signals
Tests should cover UFS1/UFS2 inode load/writeback, inline and page-backed symlinks, direct/indirect/double/triple-indirect reads and writes, sparse writes, tail extension, failed writes, eviction of deleted files, setattr truncation grow/shrink, and synchronous writeback. Build signals include successful compilation of address-space operations and get-block integration.

