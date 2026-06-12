# Research: sources/linux/fs/ext4/balloc.c

## Purpose
This file provides ext4 block-group geometry helpers, block bitmap initialization and validation entry points, free-cluster accounting, metadata-block allocation, sparse-superblock/group-descriptor accounting, and allocation goal selection. It is foundational for ext4's block allocator and mount-time free-space accounting.

## Important APIs and Data Structures
- `ext4_get_group_number()` and `ext4_get_group_no_and_offset()` translate filesystem block numbers to block-group numbers and cluster offsets.
- `ext4_get_group_desc()` returns an in-memory group descriptor from the superblock's descriptor buffer array.
- `ext4_get_group_info()` returns allocator group metadata.
- `ext4_read_block_bitmap_nowait()`, `ext4_wait_block_bitmap()`, and `ext4_read_block_bitmap()` load and validate block bitmaps.
- `ext4_claim_free_clusters()` reserves free clusters in dirty-cluster accounting after checking root and reserved pools.
- `ext4_should_retry_alloc()` decides whether ENOSPC should wait for journal commit or discard work before retrying.
- `ext4_new_meta_blocks()` allocates metadata blocks via multiblock allocation.
- `ext4_count_free_clusters()`, `ext4_bg_has_super()`, `ext4_bg_num_gdb()`, `ext4_num_base_meta_blocks()`, and `ext4_inode_to_goal_block()` provide filesystem geometry and accounting helpers.

## Control Flow
Bitmap reads start by fetching the group descriptor, validating the bitmap block number, acquiring a buffer, handling already-uptodate buffers, initializing uninitialized group bitmaps when descriptor checksums allow it, or submitting asynchronous metadata reads. The wait path completes I/O, checks uptodate state, clears the new flag, and validates checksums and metadata bits. Allocation accounting checks free, dirty, reserved, and privileged pools before incrementing dirty clusters.

Metadata accounting routines compute the reserved clusters used by superblocks, descriptor tables, bitmaps, and inode tables. Sparse-super logic determines which groups contain backup superblocks and descriptor blocks. Goal block selection uses the inode group, flex_bg layout, delayed allocation setting, and a simple process-coloring offset.

## Dependencies
The file depends on ext4 superblock/group descriptor definitions, buffer-head I/O, quota accounting, JBD2 journal commit behavior, multiblock allocation via `mballoc.h`, ext4 tracepoints, and KUnit static stubs. It uses checksum helpers from `bitmap.c` and metadata corruption markers from ext4 group-info state.

## Integration Points
Other ext4 code calls these helpers during mount, allocation, inode creation, block mapping, and statfs. `ext4_read_block_bitmap()` feeds the multiblock allocator. `ext4_get_group_desc()` is a central accessor for nearly every ext4 component that needs group metadata. KUnit tests can intercept selected functions through `KUNIT_STATIC_STUB_REDIRECT`.

## Risks
Incorrect block-group math can corrupt allocation decisions across the filesystem. Lazy bitmap initialization must set all metadata and padding bits correctly before the allocator trusts the bitmap. Free-cluster accounting uses approximate percpu counters before summing, so reservation and dirty-cluster conditions must remain conservative. ENOSPC retry loops are intentionally bounded and depend on journal state.

## Test and Build Signals
Build signals include ext4 core compilation and KUnit builds for allocator-related tests. Runtime tests should cover small and large block sizes, bigalloc cluster ratios, flex_bg, sparse_super and sparse_super2 layouts, uninitialized block groups, metadata checksum failures, ENOSPC retry under journaled frees, and allocation goal distribution.
