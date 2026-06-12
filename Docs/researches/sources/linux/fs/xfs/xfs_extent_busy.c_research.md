# Research: sources/linux/fs/xfs/xfs_extent_busy.c

## Purpose
This file tracks extents that have been freed in memory but are not yet safe to reuse because their freeing transactions are not durably committed or discard is still in progress. It prevents allocator reuse hazards, coordinates discard completion, and provides wait/flush mechanisms for allocation retry paths.

## Important APIs and Data Structures
- `struct xfs_extent_busy_tree` holds a spinlock, rb-tree, generation counter, and waitqueue per allocation group or realtime group.
- `struct xfs_extent_busy` entries are rb-tree nodes and transaction/discard list nodes keyed by group block number.
- Public APIs include insert, insert-discard, search, reuse, trim, clear, flush, wait-all, list-empty, allocation, and sort comparison helpers.
- Busy flags distinguish extents undergoing discard and extents that should skip discard.

## Control Flow
Insertion allocates an entry, holds the group, inserts it into the group's rb-tree while asserting non-overlap, and appends it to a transaction or discard list. Search reports no overlap, exact overlap, or partial overlap. Reuse scans for overlaps and either trims, removes, or shrinks busy extents when metadata allocations can safely consume them, or forces the log and restarts when reuse would require splitting or when userdata is involved.

Trim finds an unbusy subset of a candidate free extent and returns the busy generation for waiters. Clear removes entries from the rb-tree and list, optionally marking entries as undergoing discard rather than deleting them. Flush forces the log, avoids deadlock against the caller's own uncommitted busy extents, and waits for a generation change when needed. Wait-all scans AGs and non-zoned realtime groups until busy trees empty.

## Dependencies
The file depends on XFS group/perag/rtgroup lifetime management, allocation flags, log forcing, transactions, rb-trees, list sorting, spinlocks, waitqueues, discard coordination, and tracepoints.

## Integration Points
Allocators consult `xfs_extent_busy_search`, `xfs_extent_busy_trim`, `xfs_extent_busy_reuse`, and `xfs_extent_busy_flush` before reusing recently freed space. Transaction commit and discard paths call `xfs_extent_busy_clear`. Mount/group setup allocates the busy tree through `xfs_extent_busy_alloc`.

## Risks
The rb-tree and transaction/CIL busy lists are intentionally coupled, so the code avoids splitting busy extents because list entries are immutable in their transaction context. Deadlock avoidance is subtle when the current transaction itself owns busy extents. Discard state introduces retry delays. Zoned realtime groups bypass busy tracking, so callers must respect `xfs_group_has_extent_busy`.

## Test and Build Signals
Tests should stress low-space allocation, busy extent trimming, userdata overlap forcing, discard races, transaction-held busy extents with `XFS_ALLOC_FLAG_FREEING`, and wait-all behavior across AGs and realtime groups. The visible source shows a duplicated `void` token immediately before `xfs_extent_busy_clear`, which is a compile-time build signal.
