# Research: sources/linux/fs/btrfs/extent_map.c

## Purpose

`extent_map.c` implements Btrfs in-memory file extent mapping. It stores logical file ranges in an rb-tree, represents regular extents, holes, inline extents, preallocation, compression, pinning, and fsync logging state, and provides insertion, lookup, merge, split, replacement, range drop, unpin, logging cleanup, and memory reclaim through an asynchronous shrinker worker.

## Important APIs and Data Structures

- `extent_map_cache` is the slab cache for `struct extent_map`.
- Public lifecycle APIs: `btrfs_extent_map_init()`, `btrfs_extent_map_exit()`, `btrfs_extent_map_tree_init()`, `btrfs_alloc_extent_map()`, and `btrfs_free_extent_map()`.
- Public tree operations: `btrfs_lookup_extent_mapping()`, `btrfs_search_extent_mapping()`, `btrfs_add_extent_mapping()`, `btrfs_remove_extent_mapping()`, `btrfs_drop_extent_map_range()`, `btrfs_replace_extent_map_range()`, and `btrfs_split_extent_map()`.
- State transition APIs: `btrfs_unpin_extent_cache()` clears pinned state after writeback and records generation; `btrfs_clear_em_logging()` clears logging state and may merge maps.
- Shrinker APIs: `btrfs_free_extent_maps()` schedules asynchronous reclaim and `btrfs_init_extent_map_shrinker_work()` initializes the work item and scan counter.
- Internal helpers include `tree_insert()`, `tree_search()`, `try_merge_map()`, `merge_ondisk_extents()`, `validate_extent_map()`, `replace_extent_mapping()`, and root/inode scan helpers for reclaim.

## Control Flow

Insertion through `btrfs_add_extent_mapping()` delegates to `add_extent_mapping()`, which validates alignment/invariants in debug builds, inserts into the rb-tree, takes the tree reference, optionally links the map into `modified_extents`, attempts merge if unmodified, and updates the filesystem evictable map counter. If insertion hits `-EEXIST`, the public function searches for the overlapping/nearest map. If the requested start is already covered, it returns the existing map through `em_in`; otherwise it trims the new map to the gap between neighbors via `merge_extent_mapping()` and inserts that subset.

Lookup is rb-tree based. `btrfs_lookup_extent_mapping()` returns the first map intersecting the requested range, while `btrfs_search_extent_mapping()` can return a nearby map if no strict intersection exists. Both take an extra reference for the caller.

Map merging is conservative. `try_merge_map()` refuses pinned, compressed, logging, or modified-list maps and refuses maps with external references beyond the tree and caller references. It then checks left and right neighbors with `mergeable_maps()`, adjusts logical length/start and physical extent fields with `merge_ondisk_extents()`, preserves the maximum generation, marks `EXTENT_FLAG_MERGED`, removes the neighbor from the tree, and drops its tree reference.

Range dropping in `btrfs_drop_extent_map_range()` removes all maps intersecting an inclusive range. Partial overlaps are split with up to two preallocated spare maps. If split allocation fails, the function removes a larger map and marks the inode for full fsync when the removed map was modified and could otherwise be missed by fast fsync. Dropping the whole tree can use `drop_all_extent_maps_fast()`.

Replacement in `btrfs_replace_extent_map_range()` repeatedly drops the target range and inserts `new_em`, retrying on `-EEXIST` because concurrent operations may leave partial coverage. `btrfs_split_extent_map()` is specialized for splitting a pinned ordered extent into a prefix mapped at a new logical block and a remaining middle map; it locks the inode io-tree range while replacing/inserting maps.

The shrinker path starts with `btrfs_free_extent_maps()`, which sets an atomic scan count only if no shrinker is already running, then queues work. The worker iterates filesystem roots and inodes from saved cursors, try-locks extent-map trees, removes unpinned maps, sets full-sync when needed for new modified extents, updates cursors, and stops on scan limit, contention, reschedule need, or filesystem closing.

## Dependencies

This file depends on Linux slab, rb-tree, spin/rw locks, refcount/list primitives, and Btrfs modules for messages, roots, compression flags, inode state, extent-state locking, disk/root iteration, fs generation, delayed iput, tracepoints, and fsync full-sync flags. It uses `btrfs_inode`, `btrfs_root`, and `btrfs_fs_info` fields directly, especially `inode->extent_tree`, root inode xarray, filesystem root radix tree, evictable extent-map counter, and shrinker cursors.

## Integration Points

- `btrfs_get_extent()` and read/writeback paths depend on the extent-map tree for cached logical-to-physical mapping.
- Fast fsync uses `modified_extents`, `EXTENT_FLAG_LOGGING`, map generation, and full-sync fallback decisions.
- Ordered extent completion calls unpin/split paths after ranges are written or remapped.
- Memory pressure invokes `btrfs_free_extent_maps()` from filesystem shrinker code.
- `extent_io.c` release-folio logic drops safe extent maps using `btrfs_remove_extent_mapping()`.

## Risks

- Overlap handling is error-prone: `tree_insert()`, `tree_search()`, and range splitting must preserve non-overlapping rb-tree invariants even near `u64` wraparound.
- Refcount ownership is subtle. Tree references, lookup references, and caller references are intentionally separate; missing one `btrfs_free_extent_map()` causes leaks, while extra drops can free maps still visible in the tree.
- Fast-fsync correctness depends on modified-list handling. Dropping or merging maps with new generations without setting full-sync can lose file extent logging.
- Merge logic cannot include compressed, pinned, logging, or externally referenced maps. Over-broad merging can hide physical extent boundaries needed by compression, checksums, or fsync.
- Shrinker scanning runs under trylocks and mmap locks to reduce latency; changes must avoid blocking while holding write locks or root inode xarray locks.

## Test and Build Signals

- Build coverage requires consistency with `extent_map.h` and users in read/writeback, fsync, ordered extent, and release-folio code.
- Runtime signals include buffered read/write correctness, fsync log replay tests, compression tests, prealloc/hole handling, ordered extent split/unpin paths, memory pressure shrinker tests, and debug `validate_extent_map()` assertions.
- Tracepoints around existing-map handling and shrinker removals provide observability for insertion conflicts and reclaim behavior.
