# Research: sources/linux/fs/btrfs/free-space-cache.c

## Purpose

`free-space-cache.c` implements Btrfs free-space cache v1 and the in-memory free-space allocator indexes used by block groups. It covers lookup, creation, removal, truncation, loading, and writeout of per-block-group free-space cache inodes; runtime accounting of free extents and bitmap-backed free ranges; cluster formation for allocation locality; discard/trim state management; zoned block-group special handling; and initialization of slab caches for free-space entries and bitmaps.

## Important APIs/Data Structures

- Cache inode APIs: `lookup_free_space_inode()`, `create_free_space_inode()`, `btrfs_remove_free_space_inode()`, `btrfs_truncate_free_space_cache()`, `load_free_space_cache()`, `btrfs_write_out_cache()`, and `btrfs_wait_cache_io()`.
- Runtime allocator APIs: `btrfs_add_free_space()`, `btrfs_add_free_space_unused()`, `btrfs_add_free_space_async_trimmed()`, `btrfs_remove_free_space()`, `btrfs_find_space_for_alloc()`, `btrfs_find_space_cluster()`, `btrfs_alloc_from_cluster()`, `btrfs_return_cluster_to_free_space()`, and `btrfs_remove_free_space_cache()`.
- Trim/discard APIs: `btrfs_trim_block_group()`, `btrfs_trim_block_group_extents()`, `btrfs_trim_block_group_bitmaps()`, `btrfs_trim_fully_remapped_block_group()`, and `btrfs_is_free_space_trimmed()`.
- Cache v1 lifecycle APIs: `btrfs_free_space_cache_v1_active()`, `btrfs_set_free_space_cache_v1_active()`, `btrfs_free_space_init()`, and `btrfs_free_space_exit()`.
- `struct btrfs_free_space` represents one free-space extent or a bitmap entry. The same object participates in an offset rbtree, a bytes rbtree, temporary lists, and trim/discard accounting.
- `struct btrfs_free_space_ctl` owns the offset tree, size-sorted cached rbtree, counters, bitmap thresholds, block-group link, writeout mutex, and active trimming ranges.
- `struct btrfs_io_ctl` is a page cursor used to serialize and deserialize cache inode contents, including per-page CRCs and generation checks.
- `struct btrfs_free_cluster` groups allocator candidates into a private rbtree for metadata and SSD-spread allocation locality.
- `struct btrfs_trim_range` records ranges temporarily removed from the free-space tree during trim so cache writeout can still persist them.

## Control Flow

Cache inode setup begins with `create_free_space_inode()`, which gets an objectid and calls `__create_free_space_inode()` to insert a regular inode item with no data checksums, no CoW, preallocation, no compression, and a `BTRFS_FREE_SPACE_OBJECTID` header item keyed by block-group start. Lookup goes through `lookup_free_space_inode()`, which reuses a cached block-group inode reference or searches the root tree and reads the header's disk key before calling `btrfs_iget_path()`.

Loading v1 cache uses `load_free_space_cache()`. It rejects non-written disk cache states, looks up the cache inode using the commit root, loads into a temporary `btrfs_free_space_ctl`, validates inode generation, header generation, entry count, bitmap count, CRCs, and total free-space amount, then copies validated entries into the real block-group cache via `copy_free_space_cache()`. Invalid or mismatched cache content causes the block group to be marked `BTRFS_DC_CLEAR` and rebuilt.

Writeout starts through `btrfs_write_out_cache()`. It looks up the cache inode, initializes `btrfs_io_ctl`, locks pages and the inode extent range, writes the transaction generation, serializes extents, bitmaps, pinned extents, and active trimming ranges, zero-fills remaining pages, dirties pages, and starts writeback. `btrfs_wait_cache_io()` later waits for ordered writeback, updates the free-space header item with entry/bitmap counts and generation, updates the inode, and changes block-group disk cache state to written or error.

In-memory add/remove paths are rbtree based. `__btrfs_add_free_space()` creates an extent entry, tries to merge with adjacent extents, may convert small fragmented regions into bitmap entries through `insert_into_bitmap()`, may steal adjacent free bits back from bitmap entries to form larger extents, links the entry into both offset and bytes indexes, and queues async discard when needed. `btrfs_remove_free_space()` finds the covering extent or bitmap, splits or shrinks extent entries, clears bitmap bits, updates discard counters, and loops across multiple entries if the removed range spans entries.

Allocation uses `btrfs_find_space_for_alloc()`, which calls `find_free_space()` against either the size-sorted rbtree or the offset rbtree depending on starting offset. It accounts for full-stripe alignment, clears bitmap bits or shrinks extent entries, updates discard-saved counters, and re-adds alignment gaps with the original trim state.

Cluster creation uses `btrfs_find_space_cluster()`. It chooses minimum and first-contiguous thresholds based on mount mode and block-group type, tries extent-only clustering first, then bitmap clustering. Successful setup removes entries from the main cache and links them into the cluster tree. `btrfs_alloc_from_cluster()` allocates from the cluster tree and updates global free-space/discard counters under both cluster and control locks.

Trimming first freezes the block group, then walks extent entries with `trim_no_bitmap()` and bitmap entries with `trim_bitmaps()`. Ranges are removed from the free-space cache, placed in `trimming_ranges`, discarded with `btrfs_discard_extent()`, then re-added as trimmed or untrimmed according to discard success. Async trimming stops after one successful trim, while full trimming keeps scanning unless interrupted.

Zoned block groups bypass normal free-space rbtree entries. `__btrfs_add_free_space_zoned()` updates free-space counters, allocation offset, unusable bytes, and reclaim/unused state based on zone capacity and allocation pointer constraints. `btrfs_remove_free_space()` for zoned mode mainly advances `alloc_offset` during log replay edge cases.

## Dependencies

This file depends on the header contract from `free-space-cache.h` for exposed structs, trim states, and prototypes. It uses `fs.h` for `btrfs_fs_info`, mount options, zoned checks, block sizes, shutdown state, and allocation masks. It calls inode-item functionality through `btrfs_insert_empty_inode()` and `btrfs_truncate_inode_items()`. It also integrates with transaction, disk I/O, extent I/O, file item, block-group, discard, relocation, subpage, messages, super, and extent-tree helpers through included headers.

The on-disk cache format depends on `struct btrfs_free_space_header` and `struct btrfs_free_space_entry` accessors. Runtime accounting depends heavily on `struct btrfs_block_group` fields such as `free_space_ctl`, `disk_cache_state`, `io_ctl`, `cluster_list`, `used`, `bytes_super`, `flags`, `runtime_flags`, `discard_cursor`, zoned fields, and block-group locks.

## Integration Points

- Extent allocation and freeing paths call `btrfs_add_free_space()` and `btrfs_remove_free_space()` to keep each block group's in-memory allocator view current.
- Transaction commit code writes dirty block-group caches through `btrfs_write_out_cache()` and later validates completion through `btrfs_wait_cache_io()`.
- Mount/caching code uses `load_free_space_cache()` to avoid full extent-tree scans when a valid v1 cache inode exists.
- Discard workers use `btrfs_trim_block_group_extents()` and `btrfs_trim_block_group_bitmaps()` for async discard and `btrfs_trim_block_group()` for full trim operations.
- Clustered allocation paths use `btrfs_find_space_cluster()`, `btrfs_alloc_from_cluster()`, and `btrfs_return_cluster_to_free_space()`.
- Space-cache mount-option changes use `btrfs_set_free_space_cache_v1_active()` to remove cache inodes and commit the superblock cache-generation transition.
- Sanity tests under `CONFIG_BTRFS_FS_RUN_SANITY_TESTS` use `test_add_free_space_entry()` and `test_check_exists()`.

## Risks

- Lock ordering is delicate: the file combines block-group locks, `ctl->tree_lock`, cluster locks, transaction dirty list locks, data rwsems, inode extent locks, and `cache_writeout_mutex`.
- Cache v1 validity relies on inode generation, header generation, CRCs, counts, and total free-space matching. Partial writeout or stale cache content must fail closed and rebuild.
- Bitmap and extent entries may share offsets; insertion and lookup intentionally order extent entries before bitmap entries. Incorrect ordering can break allocation and removal.
- Discard/trim accounting is stateful. `TRIMMED`, `UNTRIMMED`, and `TRIMMING` states affect discardable counters and async discard scheduling.
- Writeout must include pinned extents and active trimming ranges or a crash/remount can lose free-space visibility.
- `io_ctl` uses page-sized bitmaps and first-page CRC/generation layout; cache inode size and CRC area constraints can produce `-ENOSPC`.
- Zoned mode uses a separate accounting model. Accidentally applying normal rbtree allocation assumptions to zoned block groups would be wrong.
- Several internal consistency failures abort transactions or return `-EIO`/`-EUCLEAN`, so malformed free-space state has filesystem-wide consequences.

## Test/Build Signals

- Compile-time coverage is gated by normal Btrfs build configuration plus optional `CONFIG_BTRFS_FS_RUN_SANITY_TESTS` exports.
- Slab cache creation in `btrfs_free_space_init()` must succeed for both `btrfs_free_space` entries and page-sized bitmap objects.
- Runtime validation logs and rebuilds v1 cache on bad generations, CRC mismatches, duplicate entries, incorrect free-space totals, and incorrect extent counts.
- Sanity-test helpers can directly create extent or bitmap entries and query range existence.
- Important behavior signals include successful mount cache load, transaction cache writeout completion, discard counter updates, cluster setup traces, and absence of transaction aborts in cache update paths.
