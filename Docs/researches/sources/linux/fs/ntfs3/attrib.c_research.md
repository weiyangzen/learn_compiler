# Research: sources/linux/fs/ntfs3/attrib.c

## Purpose
This file implements ntfs3 attribute storage management: resident/nonresident conversion, cluster allocation and deallocation, size changes, data block mapping, sparse/compressed frame handling, and fallocate-style range operations.

## Important APIs/Data Structures
Major APIs include `attr_allocate_clusters`, `attr_make_nonresident`, `attr_set_size_ex`, `attr_data_get_block`, `attr_data_get_block_locked`, `attr_data_write_resident`, `attr_load_runs_vcn`, `attr_load_runs_range`, `attr_is_frame_compressed`, `attr_allocate_frame`, `attr_collapse_range`, `attr_punch_hole`, `attr_insert_range`, and `attr_force_nonresident`. Key structures are `struct ntfs_inode`, `struct ATTRIB`, `struct ATTR_LIST_ENTRY`, `struct mft_inode`, and `struct runs_tree`.

## Control Flow
Run data is loaded from nonresident attribute runlists by `attr_load_runs`. Allocation flows through `attr_allocate_clusters`, which asks the volume bitmap for free space, appends runs, optionally zeroes blocks, and rolls back partial allocations on failure. Size changes in `attr_set_size_ex` handle resident growth, conversion to nonresident, delayed allocation, preallocation, segment splitting, shrink deallocation, and inode size/byte updates. Data mapping first checks cached real and delayed runs, then locks the inode/run tree for slow-path allocation or sparse/compressed handling. Range operations enumerate attribute segments, rewrite packed runs, adjust list entries, update primary attribute sizes, and mark bad inodes when recovery is too complex.

## Dependencies
The file depends on `debug.h`, `ntfs.h`, and `ntfs_fs.h`, plus kernel folio, block zeroing, and allocation APIs. It calls run-tree helpers, bitmap/free-space functions, MFT record pack/insert/remove helpers, attribute list helpers, delayed allocation accounting, and inode dirtying.

## Integration Points
File I/O, mmap/writeback, compression, sparse files, delayed allocation, truncate, fallocate, and WOF/external compression readers depend on this file for mapping VCNs to LCNs and keeping on-disk attribute records coherent.

## Risks
The highest-risk areas are rollback after partially updated runs, attribute-list layout changes, compressed-frame alignment, delayed allocation conversion, and marking bad inodes when metadata cannot be restored. Some paths intentionally preflight free cluster and MFT availability because deep insertion failures are difficult to undo. Size fields must keep `alloc_size`, `data_size`, `valid_size`, `total_size`, VFS `i_size`, and `inode_set_bytes` consistent.

## Test/Build Signals
Tests should exercise resident-to-nonresident conversion, truncate grow/shrink, sparse hole allocation, compressed frame writes, delayed allocation, ENOSPC rollback, fallocate collapse/punch/insert, and WOF frame metadata when `CONFIG_NTFS3_LZX_XPRESS` is enabled. Build signals include clean warning output from the ntfs3 Makefile's strict flags.
