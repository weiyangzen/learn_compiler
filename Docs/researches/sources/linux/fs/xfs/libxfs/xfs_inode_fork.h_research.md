# Research: sources/linux/fs/xfs/libxfs/xfs_inode_fork.h

## Purpose
Defines the in-core inode fork representation and declares fork formatting, extent tree, and fork utility functions for XFS.

## Important APIs and Data Structures
Defines `struct xfs_ifork` with inline data or extent-tree root, btree root, extent count, format, tree height, sequence counter, and need-extents flag. Defines worst-case extent count growth macros such as `XFS_IEXT_ADD_NOSPLIT_CNT`, `XFS_IEXT_PUNCH_HOLE_CNT`, and `XFS_IEXT_REFLINK_END_COW_CNT`. Provides inline helpers for fork format, extent counters, large extent-count limits, disk fork counters, cursor movement, peeking, and `for_each_xfs_iext`.

## Control Flow
Most logic is inline selection and iteration. Disk extent counters are decoded from either normal or large-counter dinode fields. Cursor helper wrappers advance or copy cursors before calling `xfs_iext_get_extent`. `xfs_need_iread_extents` uses acquire semantics to pair with fork-format initialization in the C file.

## Dependencies
The header depends on XFS dinode formats, fork constants, bmbt record types, extent cursor definitions, and mount feature limits. It declares external functions implemented in inode fork and extent tree code.

## Integration Points
Included by inode buffer conversion, bmap, attr, reflink, COW, repair, and flush code. The extent count growth macros are used to reserve capacity before mapping operations. The iteration macro is the common way to walk in-core extents.

## Risks
`struct xfs_ifork` layout and semantics are shared widely; changes affect inode memory state across the filesystem. Incorrect maximum extent count limits can cause premature `EFBIG` or counter overflow. The memory-ordering contract of `if_needextents` must match the initialization paths.

## Test and Build Signals
Compile-time failures in fork users indicate API drift. Runtime coverage includes mapping operations that add, remove, and iterate extents, btree-fork lazy reads, attr fork manipulation, and large extent-count upgrade paths.
