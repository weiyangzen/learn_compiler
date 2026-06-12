# Research: sources/linux/fs/xfs/xfs_zone_alloc.c

## Purpose
This file implements the zoned realtime allocator for XFS. It manages open zones, allocates sequential write targets, maps completed writes into inode data forks, accounts reclaimable/free zones, initializes zone state at mount, and tears zone state down at unmount.

## Important APIs/data structures
Public APIs include `xfs_open_zone_put`, `xfs_zoned_have_reclaimable`, `xfs_zone_alloc_and_submit`, `xfs_zoned_end_io`, `xfs_zone_free_blocks`, `xfs_open_zone`, `xfs_zoned_wake_all`, `xfs_zone_rgbno_is_valid`, `xfs_mount_zones`, and `xfs_unmount_zones`. Core structures are `struct xfs_open_zone`, `struct xfs_zone_info`, and `struct xfs_zone_alloc_ctx`, with per-zone allocation/written counters, open-zone lists, free-zone xarray marks, and reclaim buckets.

## Control flow
Writeback selects a cached, existing, or newly opened zone according to write hints and packing policy, reserves blocks from `oz_allocated`, splits ioends when needed, and submits either zone-append or conventional writes. Completion calls `xfs_zoned_end_io`, which allocates transactions, remaps data extents, frees old blocks or handles GC races, increments written counters, and marks zones full. Mount validates zoned prerequisites, builds `xfs_zone_info`, queries hardware/rmap write pointers, categorizes zones as free/open/reclaimable/full, sets free counters, and starts GC support.

## Dependencies
The file depends on realtime groups, rmap inodes, bmap/refcount updates, iomap ioends, block zone queries, xarray group marks, free counters, writeback hints, tracepoints, and the GC and reservation helpers in neighboring zoned files.

## Integration points
It connects XFS writeback to zoned block device constraints and exposes mount/unmount hooks for zoned filesystems. GC uses the same open-zone and remap machinery to relocate live data. Space reservation code and free-counter code depend on its available/reclaimable accounting.

## Risks
Risks include write pointer mis-reconstruction for conventional zones, stale inode cached-zone references, open-zone limit deadlocks, incorrect reclaim bucket transitions, remap races with user writes, and inconsistent rmap used-block counters. Sequential zone appends must use the returned sector at completion.

## Test/build signals
Build with `CONFIG_XFS_RT` and zoned support. Runtime signals include zoned mount validation, open-zone limit tests, sequential and conventional RT writes, crash recovery of write pointers, GC race tests, zone append completion handling, rmap counter corruption detection, and shutdown wakeups.
