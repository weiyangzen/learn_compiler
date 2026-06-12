# Research: sources/linux/fs/xfs/xfs_zone_alloc.h

## Purpose
This header defines the external interface for XFS zoned allocation. It exposes reservation flags, the per-write allocation context, write submission/completion hooks, zone free/accounting helpers, and mount/unmount hooks with stubs when realtime support is disabled.

## Important APIs/data structures
`struct xfs_zone_alloc_ctx` carries an optional `open_zone` and `reserved_blocks`. Flags are `XFS_ZR_GREEDY`, `XFS_ZR_NOWAIT`, and `XFS_ZR_RESERVED`. Declared APIs include `xfs_zoned_space_reserve`, `xfs_zoned_space_unreserve`, `xfs_zoned_add_available`, `xfs_zone_alloc_and_submit`, `xfs_zone_free_blocks`, `xfs_zoned_end_io`, `xfs_open_zone_put`, `xfs_zoned_wake_all`, `xfs_zone_rgbno_is_valid`, `xfs_mark_rtg_boundary`, `xfs_zoned_default_resblks`, and `xfs_zoned_show_stats`.

## Control flow
Callers reserve zoned space into a context before write allocation, pass ioends through `xfs_zone_alloc_and_submit`, complete writes through `xfs_zoned_end_io`, and release unused reservations through `xfs_zoned_space_unreserve`. Mount code calls `xfs_mount_zones` and `xfs_zone_gc_start`; unmount paths call stop/unmount helpers.

## Dependencies
The header depends on XFS mount, transaction, realtime group, inode, and iomap ioend types supplied by including files. `CONFIG_XFS_RT` controls whether zoned mount/GC hooks are real declarations or inert stubs.

## Integration points
It is the shared contract between XFS writeback, realtime block freeing, mount setup, stats display, and zoned garbage collection.

## Risks
Flag semantics are important: `NOWAIT` must not block, `RESERVED` consumes protected capacity, and `GREEDY` can return fewer blocks than requested. Stub behavior returns `-EIO` for `xfs_mount_zones`, so configuration-dependent callers must guard feature availability.

## Test/build signals
Build both `CONFIG_XFS_RT=y` and disabled configurations. Runtime tests should cover reservation/unreservation balance, nowait failures, reserved pool use, ioend submission, free-block accounting, and stats visibility.
