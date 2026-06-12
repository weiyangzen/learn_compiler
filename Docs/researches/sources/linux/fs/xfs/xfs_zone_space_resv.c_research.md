# Research: sources/linux/fs/xfs/xfs_zone_space_resv.c

## Purpose
This file implements space reservation for zoned XFS realtime allocation. It coordinates user-visible free extent reservations with instantly available write capacity, manages waiters that need GC to free space, and defines default reserved block budgets for zoned filesystems.

## Important APIs/data structures
Public functions include `xfs_zoned_default_resblks`, `xfs_zoned_resv_wake_all`, `xfs_zoned_add_available`, `xfs_zoned_space_reserve`, and `xfs_zoned_space_unreserve`. The local `struct xfs_zone_reservation` records a waiting task and requested block count. Reservation behavior is controlled by `XFS_ZR_GREEDY`, `XFS_ZR_NOWAIT`, and `XFS_ZR_RESERVED`.

## Control flow
`xfs_zoned_space_reserve` first decrements total realtime extents, optionally flushes inodegc, optionally performs greedy partial reservation, then reserves immediately available capacity. If available capacity is exhausted, waiters queue on `zi_reclaim_reservations`, wake GC if needed, and sleep until space appears, shutdown happens, or a signal arrives. `xfs_zoned_add_available` adds newly available blocks and wakes reservations that can now be satisfied. Unreserve returns both available and total counters and drops any cached open zone.

## Dependencies
The file depends on XFS free counters, inodegc flushing, zoned GC state, reservation/open-zone state in `xfs_zone_info`, task states, signals, and realtime extent semantics where rtextsize is fixed at one filesystem block.

## Integration points
Write allocation paths reserve through this file before submitting zoned I/O. GC completion and zone reset paths call `xfs_zoned_add_available`. GC calls `xfs_zoned_resv_wake_all` when it goes idle so waiters can re-check progress.

## Risks
Deadlock avoidance depends on separating total capacity from instantly available capacity and allowing reserved-pool users to bypass normal wait ordering. Greedy reservations can change requested lengths and must be reflected in the allocation context. Wait-list ordering and wake accounting must not starve older reservations.

## Test/build signals
Test nowait `-EAGAIN`, signal interruption, shutdown `-EIO`, greedy short reservations, reserved-pool allocation, GC wakeups, and correct counter restoration after unreserve or failed second-stage reservation.
