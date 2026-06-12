# Research: sources/linux/fs/btrfs/free-space-cache.h

## Purpose

`free-space-cache.h` declares the in-memory free-space cache model and the public API for Btrfs free-space cache v1, block-group free-space accounting, cluster allocation, trim/discard operations, and cache v1 activation. It is the contract consumed by allocator, block-group, discard, mount, transaction, and sanity-test code.

## Important APIs/Data Structures

- `enum btrfs_trim_state` tracks whether a free-space extent or bitmap is untrimmed, trimmed, or temporarily trimming.
- `struct btrfs_free_space` is the core free-space record. It contains offset and size rb-tree nodes, logical `offset`, free `bytes`, `max_extent_size` cache for bitmaps, optional `bitmap`, list linkage, trim state, and bitmap extent count.
- `struct btrfs_free_space_ctl` owns a block group's free-space indexes and counters: `tree_lock`, offset tree, bytes tree, total free space, extent threshold, extent count, bitmap count, allocation unit, block-group start, discardable statistics, policy operations, block-group pointer, writeout mutex, and trimming ranges.
- `struct btrfs_free_space_op` allows a policy callback to decide when an entry should be represented as a bitmap.
- `struct btrfs_io_ctl` stores page-cursor state for serialized free-space cache inode I/O.
- Cache inode APIs include `lookup_free_space_inode()`, `create_free_space_inode()`, `btrfs_remove_free_space_inode()`, `btrfs_truncate_free_space_cache()`, `load_free_space_cache()`, `btrfs_write_out_cache()`, and `btrfs_wait_cache_io()`.
- Free-space APIs include `btrfs_init_free_space_ctl()`, add/remove functions, cache teardown, allocation search, dump, cluster setup/allocation/return, and trim functions.
- Cache v1 APIs include `btrfs_free_space_cache_v1_active()` and `btrfs_set_free_space_cache_v1_active()`.

## Control Flow

Callers initialize a block group's control object with `btrfs_init_free_space_ctl()`, then populate it from either a v1 cache inode through `load_free_space_cache()` or from another block-group caching path using the add APIs. Allocation code searches and consumes ranges through `btrfs_find_space_for_alloc()` or cluster APIs. Freeing code returns ranges through `btrfs_add_free_space()` variants, and extent allocation removes ranges through `btrfs_remove_free_space()`.

Cache v1 persistence flows through the inode-oriented functions. A block group may create or look up a dedicated cache inode, write out serialized free-space state with `btrfs_write_out_cache()`, wait and finalize metadata with `btrfs_wait_cache_io()`, truncate stale cache data, or remove the cache inode during cleanup.

Trim operations are exposed as whole-block-group trim and split extent/bitmap async trim functions. `btrfs_trim_interrupted()` lets implementation code stop promptly on fatal signal or freezer activity.

## Dependencies

The header includes Linux rbtree, list, spinlock, mutex, and freezer facilities, plus `fs.h` for core Btrfs types and helpers. It forward declares `inode`, `page`, `btrfs_fs_info`, `btrfs_path`, `btrfs_trans_handle`, and trim-related structures to avoid broader include coupling.

The declared structures depend on block-group and free-cluster definitions from other Btrfs headers at use sites. The public prototypes assume transaction, root-tree, inode, discard, and allocator subsystems provide the underlying operations.

## Integration Points

- `free-space-cache.c` implements all declared APIs and owns the runtime behavior.
- Block-group setup and teardown use `btrfs_init_free_space_ctl()` and `btrfs_remove_free_space_cache()`.
- Extent allocation and freeing code use the add, remove, allocation, and cluster APIs.
- Discard code uses trim-state helpers, discardable counters, and trim entry points.
- Transaction commit/writeback code uses the cache inode writeout and wait APIs.
- Mount/remount option handling uses cache v1 active/set APIs.
- Sanity tests can use `test_add_free_space_entry()` and `test_check_exists()` when built with `CONFIG_BTRFS_FS_RUN_SANITY_TESTS`.

## Risks

- `struct btrfs_free_space_ctl` is concurrency sensitive. Callers must respect `tree_lock` and `cache_writeout_mutex` expectations imposed by the implementation.
- Trim-state helpers look simple but drive discard accounting; misuse can make discard workers skip or repeat ranges.
- `bitmap_extents`, `max_extent_size`, and bytes-index ordering are internal invariants that callers should not modify directly.
- The v1 cache functions operate on special hidden inodes and transaction state; calling them outside expected transaction/writeback phases risks deadlocks or stale cache state.
- The API includes separate behavior for zoned and non-zoned block groups in the implementation, but this distinction is not obvious from each prototype.

## Test/Build Signals

- The header must compile across normal and sanity-test builds; test-only prototypes are only visible under `CONFIG_BTRFS_FS_RUN_SANITY_TESTS`.
- Successful builds validate type visibility through the forward declarations and included `fs.h`.
- Runtime signals for the API are mostly produced by the implementation: cache load/write success, allocator ENOSPC behavior, trim interruption handling, discardable counter updates, and v1 cache cleanup commits.
