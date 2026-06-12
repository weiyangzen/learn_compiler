# Research: sources/linux/fs/xfs/xfs_iwalk.h

## Purpose
This header declares the XFS inode and inode-btree walk callback interfaces and public walker functions.

## Important APIs and Data Structures
It defines callback types `xfs_iwalk_fn` and `xfs_inobt_walk_fn`, declares `xfs_iwalk`, `xfs_iwalk_threaded`, and `xfs_inobt_walk`, and defines the `XFS_IWALK_SAME_AG` flag plus `XFS_IWALK_FLAGS_ALL`.

## Control Flow
There is no executable control flow. The comments define callback return semantics: zero continues, any nonzero value stops and propagates, and `-ECANCELED` is reserved as a caller-requested stop value that the walker itself will not generate.

## Dependencies
The header depends on XFS mount, transaction, inode number, allocation group number, and incore inobt record types from surrounding XFS headers.

## Integration Points
`xfs_iwalk.c` implements the declared walkers. `xfs_itable.c` uses the interfaces for bulkstat and inumbers. Callers use `XFS_IWALK_SAME_AG` for AG-limited bulk requests and pass callback data through the `void *data` parameter.

## Risks
The callback return contract is part of higher-level cursor handling; treating `-ECANCELED` as a hard error in callers would break full-buffer iteration semantics. Flags must remain validated against `XFS_IWALK_FLAGS_ALL` in the implementation.

## Test and Build Signals
Build signals include successful compilation of inode-table and walker implementation files. Runtime signals are indirect through bulkstat/inumbers walkers, AG-scoped iteration, threaded walking, and callback-abort behavior.
