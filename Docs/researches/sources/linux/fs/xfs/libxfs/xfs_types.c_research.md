# Research: sources/linux/fs/xfs/libxfs/xfs_types.c

## Purpose
This file implements typed verifier helpers for XFS block numbers, inode numbers, realtime block ranges, inode counts, directory/attribute offsets, and file offsets. The helpers enforce address-space bounds and avoid static metadata where appropriate.

## Important APIs/Data Structures
- `xfs_verify_fsbno` and `xfs_verify_fsbext` validate data-device filesystem block pointers and extents within one AG and outside static AG metadata.
- `xfs_verify_ino`, `xfs_is_sb_inum`, and `xfs_verify_dir_ino` validate inode numbers and reject internal inode numbers for directory entries.
- `xfs_verify_rtbno` and `xfs_verify_rtbext` validate realtime block pointers/ranges, including RTG boundaries and RTSB reservation.
- `xfs_icount_range` and `xfs_verify_icount` compute valid inode-count ranges from per-AG geometry.
- `xfs_verify_dablk`, `xfs_verify_fileoff`, and `xfs_verify_fileext` validate logical offsets.

## Control Flow
Extent validators first reject integer wraparound, then validate first and last blocks, then enforce same-AG or same-RTG constraints. Inode validation converts filesystem inode numbers to AG and AG inode components and confirms round-trip consistency before checking per-AG valid ranges. RT block validation branches between RTG-aware and legacy single-realtime-device logic.

## Dependencies
The file depends on mount/superblock geometry, per-AG iteration, realtime bitmap/group helpers, quota inode checks, AG block count helpers, and XFS block/inode conversion macros.

## Integration Points
These verifiers are used by metadata validators, superblock write checks, btree record checks, scrub/repair code, and any code that needs to validate persisted block or inode references before trusting them.

## Risks
The helpers define what metadata addresses are considered valid; overly permissive checks can allow corruption, while overly strict checks can reject valid legacy or realtime layouts. RTG logic must stay synchronized with `xfs_rtgroup_extents`, RTSB placement, and group boundary rules.

## Test/Build Signals
Signals include metadata verifier failures, scrub findings, mount/write validation of superblock counters, fuzzed metadata tests for boundary conditions, and realtime group tests covering first RTG, last RTG, and cross-group extents.
