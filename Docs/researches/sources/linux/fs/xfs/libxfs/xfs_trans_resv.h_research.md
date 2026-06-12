# Research: sources/linux/fs/xfs/libxfs/xfs_trans_resv.h

## Purpose
This header defines the structures and public APIs for precomputed XFS transaction log reservations. It also declares log operation count constants and reservation calculators used by transaction allocation, minimum log sizing, deferred operations, and atomic writes.

## Important APIs/Data Structures
- `struct xfs_trans_res` stores per-ticket log bytes, log count, and log flags.
- `struct xfs_trans_resv` contains named reservations for writes, truncates, namespace operations, inode free/change, growfs, attributes, quota, superblock sync, fsync timestamp updates, and atomic IO completion.
- `M_RES(mp)` retrieves the mount reservation table.
- Directory reservation macros compute directory operation log bytes and counts.
- Public calculators include `xfs_trans_resv_calc`, `xfs_allocfree_block_count`, finish reservation helpers, minlog helpers, and atomic write reservation helpers.

## Control Flow
The header has declarations and macros only. Runtime control is in `xfs_trans_resv.c`; callers select the appropriate `struct xfs_trans_res` entry or calculator based on operation type.

## Dependencies
It depends on `struct xfs_mount` and on XFS geometry macros/types included by callers. Reservation structures are embedded in the mount and referenced through `M_RES`.

## Integration Points
Used by transaction allocation, log sizing, mount initialization, namespace and write paths, deferred intent completion, quota, growfs, and atomic-write configuration. The constants here must match the calculations in `xfs_trans_resv.c`.

## Risks
Changing logcount constants or struct layout affects reservation behavior globally. The historical reflink log count constants are explicitly for minimum log size only; using them for runtime reservations would over-reserve. Macro calculations depend on initialized mount directory and btree geometry.

## Test/Build Signals
Compile coverage catches missing calculators. Runtime signals include successful mount with valid log sizes, no transaction reservation overruns under metadata stress, and correct behavior for feature combinations such as reflink, rmapbt, parent pointers, and realtime.
