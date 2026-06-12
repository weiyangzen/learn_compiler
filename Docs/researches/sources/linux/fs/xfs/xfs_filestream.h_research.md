# Research: sources/linux/fs/xfs/xfs_filestream.h

## Purpose
This header declares the filestream allocator interface and provides a helper to test whether an inode should use filestream allocation policy.

## Important APIs and Data Structures
- `xfs_filestream_mount` and `xfs_filestream_unmount` manage the mount-level filestream MRU cache.
- `xfs_filestream_deassociate` removes an inode association from the cache.
- `xfs_filestream_select_ag` chooses an allocation group for a bmap allocation.
- `xfs_inode_is_filestream` returns true if filestreams are enabled for the mount or the inode has the filestream di flag.

## Control Flow
Only the inline predicate has executable behavior: it checks the mount feature first, then the inode `XFS_DIFLAG_FILESTREAM` bit. The other declarations support allocation code that chooses AGs and lifecycle code that manages the cache.

## Dependencies
The header depends on XFS mount, inode, bmalloc, allocation argument, extent-length, and di-flag definitions supplied by including code.

## Integration Points
Allocation paths use `xfs_inode_is_filestream` to decide whether to call `xfs_filestream_select_ag`. Mount code calls the cache lifecycle functions. Inode policy or teardown paths call deassociation.

## Risks
Policy is broad when the mount feature is enabled: every inode appears filestream-enabled. Callers must ensure the mount cache exists before selecting AGs and must hold/release allocation references according to `xfs_filestream.c`.

## Test and Build Signals
Build coverage should compile callers with filestream mount options on and off. Functional tests should verify mount-wide and per-inode filestream behavior select AGs consistently.
