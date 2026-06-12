# Research: sources/linux/fs/xfs/libxfs/xfs_trans_space.h

## Purpose
This header defines block-space reservation macros and public helper declarations for XFS transactions. It models worst-case metadata block needs for bmap, rmap, realtime rmap, directory, attribute, inode allocation, quota, growfs, and namespace operations.

## Important APIs/Data Structures
- Bmap/rmap/realtime-rmap macros estimate contiguous records per block and blocks needed for record insertion.
- Directory/attribute macros such as `XFS_DAENTER_*`, `XFS_DIRENTER_SPACE_RES`, and `XFS_DIRREMOVE_SPACE_RES` estimate btree and bmap block needs.
- `XFS_IALLOC_SPACE_RES`, `XFS_IFREE_SPACE_RES`, `XFS_ATTRSET_SPACE_RES`, and related macros provide operation-level block estimates.
- Function declarations expose namespace-specific calculations implemented in `xfs_trans_space.c`.

## Control Flow
The header is macro-heavy and has no runtime control flow itself. Macros compose mount geometry and feature predicates to produce worst-case block counts, while the C file wraps them with operation-specific decisions.

## Dependencies
It depends on initialized mount btree geometry arrays, inode geometry, directory geometry, and feature predicates such as `xfs_has_finobt`. Realtime rmap macros depend on `m_rtrmap_mxr/mnr/maxlevels`.

## Integration Points
Used by namespace, attribute, quota, growfs, and allocation callers to reserve filesystem blocks before transactional changes. Also included by `xfs_trans_resv.c` where log reservations need related block-count estimates.

## Risks
Macros can evaluate arguments multiple times and depend on initialized mount fields. Reservation formulas are conservative but feature-sensitive; changing btree geometry or record packing must be reflected here to avoid ENOSPC or over-reservation behavior.

## Test/Build Signals
Signals include ENOSPC correctness tests, namespace/attribute/quota/growfs stress, and mount configurations with finobt, rmapbt, realtime rmap, and varying block sizes.
