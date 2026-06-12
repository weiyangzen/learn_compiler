# Research: sources/linux/fs/xfs/xfs_zone_priv.h

## Purpose
This private header defines internal zoned XFS state shared by allocation, garbage collection, space reservation, and stats code. It is not a public VFS or ioctl interface.

## Important APIs/data structures
`struct xfs_open_zone` tracks an open realtime group zone, including list membership, refcount, allocation lock, allocated and written block counters, write-life hint, GC ownership, and owning `struct xfs_rtgroup`. `struct xfs_zone_info` tracks reservation waiters, open-zone lists and counts, free-zone count, wait queue, GC thread, reset list, and reclaim bucket bitmaps. `XFS_ZONE_USED_BUCKETS` defines ten utilization buckets. Declarations include `xfs_open_zone`, `xfs_zone_gc_reset_sync`, `xfs_zoned_need_gc`, `xfs_zoned_have_reclaimable`, `xfs_zone_gc_mount`, `xfs_zone_gc_unmount`, and `xfs_zoned_resv_wake_all`.

## Control flow
Allocation opens and references `xfs_open_zone` objects, updates `oz_allocated` under `oz_alloc_lock`, and advances `oz_written` after remap completion. GC and freeing code move realtime groups through reclaim buckets and reset lists in `xfs_zone_info`. Reservation waiters sleep on or are woken through the zone info queues and list.

## Dependencies
The header depends on realtime groups, Linux list/spinlock/atomic/waitqueue/RCU primitives, write-life hints, and XFS mount state supplied by includers.

## Integration points
It is included by `xfs_zone_alloc.c`, `xfs_zone_gc.c`, `xfs_zone_info.c`, and `xfs_zone_space_resv.c`, forming their shared internal ABI.

## Risks
The split lock model is subtle: allocation counters, open-zone lists, reservation lists, reset lists, and reclaim buckets each have separate synchronization. Refcount and RCU lifetime rules must be respected by all users to avoid dangling realtime group references.

## Test/build signals
Lockdep and KCSAN-style stress are useful around concurrent writeback, GC, stats reads, and unmount. Build coverage should include all zoned source files to catch private-structure drift.
