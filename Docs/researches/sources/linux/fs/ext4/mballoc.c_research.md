# Research: sources/linux/fs/ext4/mballoc.c

## Purpose

`mballoc.c` implements ext4's multiblock allocator: the code that finds, reserves, commits, frees, trims, and reports block-cluster allocation state. It bridges persistent block bitmaps and group descriptors with in-memory buddy state and preallocation descriptors, so normal writes can get contiguous space while metadata, discard, resize, fast-commit replay, and debug/proc reporting all see consistent free-space accounting.

The file owns the runtime allocator lifecycle through `ext4_mb_init()` and `ext4_mb_release()`, the allocation entry point `ext4_mb_new_blocks()`, the free entry point `ext4_free_blocks()`, the resize helper `ext4_group_add_blocks()`, the trim ioctl path `ext4_trim_fs()`, the free-extent iterator `ext4_mballoc_query_range()`, and KUnit test exports under `CONFIG_EXT4_KUNIT_TESTS`.

## Important APIs and Data Structures

- `ext4_mb_new_blocks(handle_t *handle, struct ext4_allocation_request *ar, int *errp)`: main allocation entry. It handles quota/free-cluster claiming, preallocation reuse, regular buddy allocation, bitmap commit, retry after PA discard, and allocation tracing.
- `ext4_free_blocks(handle_t *handle, struct inode *inode, struct buffer_head *bh, ext4_fsblk_t block, unsigned long count, int flags)`: public free path. It validates data-zone ranges, handles `FORGET`, cluster-boundary expansion or suppression, and delegates bitmap/buddy updates to `ext4_mb_clear_bb()`.
- `ext4_mb_mark_context(...)`: idempotent bitmap/group-descriptor updater used by allocation, free, fast-commit replay, and resize paths. It reads the block bitmap, gets journal write access when a handle exists, updates group descriptor counters and checksums, updates flex group free counters, and optionally syncs metadata buffers.
- `ext4_mb_regular_allocator(struct ext4_allocation_context *ac)`: scans the goal group and then other groups under criteria such as `CR_POWER2_ALIGNED`, `CR_GOAL_LEN_FAST`, `CR_BEST_AVAIL_LEN`, `CR_GOAL_LEN_SLOW`, and `CR_ANY_FREE`.
- `ext4_mb_load_buddy()` / `ext4_mb_unload_buddy()`: load the in-memory bitmap and buddy representation for a block group from the buddy-cache inode.
- `ext4_mb_generate_buddy()`: rebuilds group buddy counters, fragment counts, first-free hints, largest-free-order xarray membership, and average-fragment-size xarray membership from an in-core bitmap.
- `ext4_mb_use_preallocated()`, `ext4_mb_new_inode_pa()`, `ext4_mb_new_group_pa()`, `ext4_discard_preallocations()`, and `ext4_mb_discard_group_preallocations()`: manage inode and locality-group preallocation spaces.
- `ext4_trim_fs()` and `ext4_try_to_trim_range()`: issue discard/TRIM for free extents while temporarily marking them used in the buddy state to prevent allocation races.
- `ext4_mballoc_query_range()`: iterates free extents in a group for callers that format allocation maps.
- Slab caches: `ext4_pspace_cachep`, `ext4_ac_cachep`, `ext4_free_data_cachep`, and `ext4_groupinfo_caches[]`.
- Optimized scan indexes: `s_mb_largest_free_orders[]` and `s_mb_avg_fragment_size[]` xarray arrays maintained in `ext4_sb_info`.

The core structures are declared in `mballoc.h`: `struct ext4_allocation_context`, `struct ext4_prealloc_space`, `struct ext4_free_extent`, `struct ext4_free_data`, `struct ext4_locality_group`, and `struct ext4_buddy`.

## Control Flow

Initialization starts with `ext4_init_mballoc()`, which creates allocator slab caches. Per-superblock setup in `ext4_mb_init()` allocates buddy offset/max arrays, optimized-scan xarrays, locality groups, last-goal state, discard work, default tunables, and then calls `ext4_mb_init_backend()` to allocate `s_group_info`, create the non-disk buddy-cache inode, and initialize one `ext4_group_info` per group.

Allocation flows through `ext4_mb_new_blocks()`. Fast-commit replay bypasses the full allocator via `ext4_mb_new_blocks_simple()`. Normal allocation first claims free clusters and quota unless delayed allocation already reserved them. It allocates an `ext4_allocation_context`, initializes goal/original extents in `ext4_mb_initialize_context()`, classifies the request as inode PA, group PA, stream allocation, or no-prealloc in `ext4_mb_group_or_file()`, and tries `ext4_mb_use_preallocated()`. If no suitable PA exists, it normalizes the request, allocates a PA descriptor, scans buddy state with `ext4_mb_regular_allocator()`, creates a new PA when useful, and commits the selected extent through `ext4_mb_mark_diskspace_used()`. On ENOSPC it discards preallocations and retries with stricter checking before failing.

The regular allocator first tries `ext4_mb_find_by_goal()`. If that fails and the caller did not request goal-only allocation, it selects a criteria pass. It may scan linearly, use largest-free-order xarrays for power-of-two aligned requests, use average-fragment-size xarrays for fast goal-length searches, or trim the goal length in `CR_BEST_AVAIL_LEN`. The group scan loads buddy state, tests group suitability, scans bitmap/buddy extents, tracks the best extent, and marks found space used in memory before the on-disk bitmap is committed.

Freeing flows through `ext4_free_blocks()`. The function resolves an optional buffer head, validates the block range, handles fast-commit replay with `ext4_free_blocks_simple()`, optionally forgets buffers, adjusts partial bigalloc clusters, and calls `ext4_mb_clear_bb()`. `ext4_mb_clear_bb()` loads the target group buddy, marks bitmap state free through `ext4_mb_mark_context()`, and either queues the freed clusters in `bb_free_root`/`s_freed_data_list` until journal commit or immediately frees buddy bits and optionally issues discard. `ext4_process_freed_data()` later makes transaction-delayed frees visible.

Preallocation control is split by type. Inode PAs live in an inode rbtree keyed by logical start and a group list keyed by physical group. Group PAs live in per-CPU locality group buckets sorted by remaining free count and also in the group list. Using a PA marks the on-disk bitmap first; releasing context later updates or deletes the PA descriptor. Discard paths mark PAs deleted, unlink them from object and group lists, load buddy/bitmap state, and return still-unused blocks to the buddy.

Trim control begins in `ext4_trim_fs()`, which converts byte ranges into cluster/group ranges, enforces discard granularity, initializes group info as needed, and calls `ext4_trim_all_free()`. The group worker scans free bits with `ext4_try_to_trim_range()`, uses `ext4_trim_extent()` to mark each free extent used during device discard, then frees it back into the buddy.

## Dependencies

This file depends on `ext4_jbd2.h` and `mballoc.h`, and through them on ext4 superblock, group descriptor, inode, journaling, quota, and block bitmap interfaces. It directly uses kernel folio/page-cache APIs for the buddy-cache inode, xarrays for optimized scan lists, rbtrees and RCU for preallocation/free queues, percpu state for locality groups and discard sequencing, workqueues for asynchronous discard, buffer-head I/O for block bitmaps, tracepoints from `trace/events/ext4.h`, KUnit static stubs, and block device discard helpers.

Important external ext4 interfaces include `ext4_read_block_bitmap*()`, `ext4_wait_block_bitmap()`, `ext4_get_group_desc()`, `ext4_free_group_clusters_set()`, `ext4_block_bitmap_csum_set()`, `ext4_group_desc_csum_set()`, `ext4_handle_dirty_metadata()`, `ext4_inode_block_valid()`, `ext4_issue_discard()`, `ext4_fc_replay_check_excluded()`, and quota helpers such as `dquot_alloc_block()` and `dquot_free_block()`.

## Integration Points

The allocator is initialized and released by ext4 mount/unmount paths through `ext4_mb_init()` and `ext4_mb_release()`. Write, delayed-allocation, extent, indirect, and metadata paths request blocks through `ext4_mb_new_blocks()` with flags in `struct ext4_allocation_request`. Truncate, migration, extent deletion, metadata cleanup, and orphan cleanup return blocks through `ext4_free_blocks()`. Online resize uses `ext4_mb_alloc_groupinfo()`, `ext4_mb_add_groupinfo()`, and `ext4_group_add_blocks()`. Fast commit replay uses `ext4_mb_new_blocks_simple()` and `ext4_mb_mark_bb()`. Proc/sysfs reporting uses the seq operations and `ext4_seq_mb_stats_show()`. `fsmap`-style consumers can use `ext4_mballoc_query_range()` to enumerate free extents.

## Risks

- Bitmap, buddy, PA, group descriptor, flex group, quota, and percpu counters must remain synchronized across journaling boundaries. Any missed counter update can create silent free-space drift.
- Lock ordering is delicate: group locks, PA locks, inode prealloc locks, locality group locks, xarray locks, folio locks, and journal access must follow the file's documented ordering.
- Buddy initialization must atomically combine on-disk bitmap state with active PAs. Dropping a PA while a group is being initialized can expose preallocated space as free if locking is wrong.
- Transaction-delayed frees protect metadata and ordered-data semantics; prematurely reusing freed clusters can corrupt data or metadata before commit.
- Bigalloc conversions between blocks and clusters are pervasive. Off-by-one errors at group boundaries or partial cluster handling can leak or double-free blocks.
- ENOSPC retry and PA discard rely on `discard_pa_seq` and retry limits; mistakes can lead to allocation livelock or avoidable ENOSPC.
- The optimized xarray scan structures are best-effort. Allocation failure during xarray insertion must remain non-fatal because linear scan is the correctness fallback.
- `ext4_mb_mark_diskspace_used()` intentionally marks invalid allocations in the bitmap before returning corruption errors to avoid reallocation, so callers must treat that path as a serious filesystem error.

## Test and Build Signals

The file exposes many KUnit-only symbols, including bitmap bit operations, simple fast-commit allocation, buddy generation/load/unload, `mb_mark_used()`, `mb_free_blocks()`, `ext4_free_blocks_simple()`, and `ext4_mb_mark_context()`. The local ext4 directory contains `mballoc-test.c` and `.kunitconfig`, which are direct signals that allocator invariants are expected to be tested with KUnit.

Runtime signals include ext4 tracepoints for allocation, preallocation, discard, trim, and bitmap/buddy load events; proc output from `ext4_mb_seq_groups_ops`, `ext4_mb_seq_structs_summary_ops`, and `ext4_seq_mb_stats_show()`; mount/sysfs tunables such as `mb_min_to_scan`, `mb_max_to_scan`, `mb_order2_req`, `mb_group_prealloc`, `mb_stream_req`, and `mb_max_linear_groups`; and ext4 error/warning paths for bitmap corruption, invalid block ranges, and buddy/group descriptor inconsistencies.
