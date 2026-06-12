# Research: sources/linux/fs/btrfs/fiemap.c

## Purpose

`fiemap.c` implements Btrfs FIEMAP reporting for files. It translates Btrfs file extent items, implicit/explicit holes, preallocated extents, delayed allocation ranges, inline extents, compression, and shared extent status into the generic Linux FIEMAP output format. The code is designed to avoid deadlocks with user buffers mapped into the same file and to handle races with ordered extent completion when FIEMAP is requested without synchronous flushing.

## Important APIs and Data Structures

- `struct btrfs_fiemap_entry` is a buffered FIEMAP record containing logical offset, physical address, length, and FIEMAP flags.
- `struct fiemap_cache` maintains a mergeable cached extent plus an intermediate array of ready records. It tracks array position, next search offset after cache flush, and emitted extent count independently of `fiemap_fill_next_extent()`.
- `BTRFS_FIEMAP_FLUSH_CACHE` is a private negative sentinel requesting that the caller unlock file/tree state, flush the intermediate cache to userspace, relock, and restart from a safe search offset.
- Public API: `btrfs_fiemap()` validates/prepares the request, optionally synchronizes ordered extents, takes the inode shared lock, and calls `extent_fiemap()`.
- Major helpers: `emit_fiemap_extent()`, `flush_fiemap_cache()`, `emit_last_fiemap_cache()`, `fiemap_search_slot()`, `fiemap_next_leaf_item()`, `fiemap_process_hole()`, and `fiemap_find_last_extent_offset()`.

## Control Flow

`btrfs_fiemap()` starts with `fiemap_prep()`. If `FIEMAP_FLAG_SYNC` is set, it waits ordered ranges before and after taking the inode shared lock. The double wait handles compression, where the first filemap writeback can start asynchronous compression and a later wait is needed for ordered extents to complete under the stable inode lock.

`extent_fiemap()` allocates the intermediate entry array, a backref share-check context, and a Btrfs path. On each `restart`, it sector-aligns the requested range, locks the inode `io_tree` range, finds the last real extent end, and searches the subvolume tree for the first relevant file extent item. Leaves are cloned by `fiemap_search_slot()` so expensive shared-extent checks do not hold a live tree leaf read-locked and so backref walking does not recurse into the same extent buffer.

The main loop walks file extent items for the inode. Gaps before the next file extent item are treated as implicit holes and delegated to `fiemap_process_hole()`. Inline extents emit `FIEMAP_EXTENT_DATA_INLINE | FIEMAP_EXTENT_NOT_ALIGNED`; compressed extents add `FIEMAP_EXTENT_ENCODED`; prealloc and explicit holes are processed for interleaved delalloc ranges; regular extents may call `btrfs_is_data_extent_shared()` to add `FIEMAP_EXTENT_SHARED`.

`fiemap_process_hole()` scans the inode io-tree for delalloc inside a hole or prealloc extent. It emits delalloc as `FIEMAP_EXTENT_DELALLOC | FIEMAP_EXTENT_UNKNOWN`. For prealloc extents, it also emits unwritten physical ranges before, between, and after delalloc ranges, checking shared state once per prealloc extent when the user requested records.

`emit_fiemap_extent()` merges adjacent extents with continuous logical and physical addresses and identical flags. It also handles races where ordered extent completion changes file extent items between leaf transitions or cache flushes: it trims or discards stale cached ranges to avoid overlapping FIEMAP output. If the intermediate array fills, it records a conservative `next_search_offset` and returns `BTRFS_FIEMAP_FLUSH_CACHE`; `extent_fiemap()` then unlocks, flushes records, adjusts `start/len`, and restarts.

At the end, if the cached extent reaches the last extent and there is no later delalloc before `i_size`, FIEMAP marks it with `FIEMAP_EXTENT_LAST`. The path is freed before flushing to the user buffer to avoid deadlocks if the FIEMAP buffer is mapped to the queried file.

## Dependencies

This file depends on Btrfs backref sharing checks, inode locks and io-tree state, file extent item accessors, path/tree search helpers, extent-buffer cloning/copying, ordered range waits, delalloc range lookup, and the generic Linux FIEMAP API (`fiemap_prep()`, `fiemap_fill_next_extent()`, FIEMAP flags). It uses sector size from `fs_info` for range alignment and Btrfs file extent item fields for physical mapping.

## Integration Points

- The inode operations FIEMAP callback uses `btrfs_fiemap()`.
- The subvolume tree supplies file extent items via Btrfs path search and leaf iteration.
- The inode `io_tree` supplies delalloc visibility for holes and prealloc extents.
- Backref walking determines `FIEMAP_EXTENT_SHARED`, with cloned leaves preventing lock recursion and long tree blocking.
- Ordered extent and compression paths interact through `FIEMAP_FLAG_SYNC` waits and through race handling in `emit_fiemap_extent()`.

## Risks

- FIEMAP must not emit overlapping extents even when ordered extents complete while an unlocked restart occurs. The cache trimming logic is complex and sensitive to off-by-one end offsets.
- The intermediate cache exists to avoid page-mkwrite deadlocks with user buffers mapped to the same file; flushing while holding path or extent locks can reintroduce that deadlock.
- Shared extent checks can be expensive; they are skipped when `fi_extents_max` is zero, but callers that request records can still pay backref-walk costs.
- Prealloc plus delalloc requires careful physical offset advancement; mistakes can report wrong physical ranges for unwritten extents.
- Cloned extent buffers must preserve `start` before copying, especially for subpage block sizes where `start` determines folio offset.

## Test and Build Signals

- Build coverage depends on `fiemap.h`, Btrfs file item accessors, backref helpers, and extent-buffer clone/copy APIs.
- Runtime tests should cover regular extents, compressed extents, shared reflinked extents, inline extents, explicit and implicit holes, preallocation, delalloc inside holes/prealloc, `FIEMAP_FLAG_SYNC`, zero `fi_extents_max`, and cache restart behavior with many extents.
- Race-sensitive signals include FIEMAP under concurrent buffered writes, ordered extent completion, compression, and user FIEMAP buffers mapped into the queried file.
