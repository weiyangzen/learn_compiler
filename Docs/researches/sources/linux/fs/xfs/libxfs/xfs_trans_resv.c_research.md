# Research: sources/linux/fs/xfs/libxfs/xfs_trans_resv.c

## Purpose
This file calculates log-space transaction reservations for XFS operations. It converts filesystem geometry, btree heights, feature flags, deferred operation intent overhead, and namespace/attribute behavior into `struct xfs_trans_resv` entries used by transaction allocation.

## Important APIs/Data Structures
- `xfs_trans_resv_calc` fills the mount reservation table.
- Public finish reservation helpers cover EFI, realtime EFI, RUI, realtime RUI, CUI, realtime CUI, and BUI completion.
- Minimum-log helpers include write, truncate, and quota allocation reservation variants.
- Atomic write helpers include `xfs_calc_max_atomic_write_fsblocks`, `xfs_calc_atomic_write_log_geometry`, and `xfs_calc_atomic_write_reservation`.
- Internal calculators cover inode logging, buffer logging, allocation/free btree updates, inode chunk allocation/free, realtime allocation, refcount updates, namespace operations, attributes, quota, growfs, and superblock sync.

## Control Flow
The file builds reservations from small primitives: buffer log overhead, per-buffer reservation, inode reservation, and btree block-count formulas. Operation-specific calculators compute one or more worst-case transaction shapes and take the maximum. `xfs_trans_resv_calc` fills permanent reservations first, computes attribute reservations before namespace reservations, applies feature-based logcount adjustments for rmap/reflink intent chains, and finally sets a default atomic IO-end reservation.

## Dependencies
It depends on mount geometry, inode geometry, allocation/rmap/refcount/realtime btree heights, directory and attribute geometry, quota formats, deferred intent log item sizing, parent pointer support, realtime bitmap sizing, and log minimum-size calculations.

## Integration Points
Transaction allocation uses the `M_RES(mp)` table populated here. Superblock sync uses `tr_sb`; namespace operations use create/link/remove/rename/symlink/mkdir reservations; write/truncate/deferred-op paths use write, truncate, and finish reservations; atomic write mount options or ioctl-like configuration use the atomic write calculators.

## Risks
Underestimation can cause log reservation overruns; overestimation can reduce concurrency or reject valid log sizes. Feature interactions are subtle: parent pointers add attribute intent overhead, realtime reflink adds RT refcount transactions, rmap/reflink add logcount adjustments, and minimum-log calculations preserve historical reflink assumptions. Atomic write calculations temporarily modify reservation state to compute minimum log size and must restore it.

## Test/Build Signals
Signals include mount minimum-log-size acceptance, xfs_log reservation assertions, stress tests for write/truncate/reflink/rmap/parent-pointer operations, realtime allocation/refcount/rmap tests, growfs tests, quota allocation tests, and atomic write geometry tests.
