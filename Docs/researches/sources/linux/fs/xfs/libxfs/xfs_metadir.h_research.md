# Research: sources/linux/fs/xfs/libxfs/xfs_metadir.h

## Purpose
Declares the metadata directory update state object and public metadir create, link, load, commit, cancel, and mkdir interfaces.

## Important APIs and Data Structures
Defines `struct xfs_metadir_update` with parent directory, path, parent-pointer args, child inode, transaction, metadata file type, and lock-state bits. Declares `xfs_metadir_load`, `xfs_metadir_start_create`, `xfs_metadir_create`, `xfs_metadir_start_link`, `xfs_metadir_link`, `xfs_metadir_commit`, `xfs_metadir_cancel`, and `xfs_metadir_mkdir`.

## Control Flow
The header documents a staged workflow: initialize an update object, call a start function to allocate resources and take locks, call create or link, then finish with commit or cancel. The lock-state bits record what teardown must release.

## Dependencies
Depends on XFS inode, transaction, parent-pointer, and `enum xfs_metafile_type` definitions. Implementations depend on directory and metadata-file helpers.

## Integration Points
Used by metadata inode features that create or load files under the metadir tree. It ties callers to the parent-pointer and transaction lifecycle implemented in `xfs_metadir.c`.

## Risks
Because the update object carries live lock and transaction ownership, callers must not reuse or partially initialize it incorrectly. Forgetting to call commit or cancel after start leaves resources held.

## Test and Build Signals
Build signals include all metadir users seeing the struct and prototypes. Runtime signals are exercised indirectly through metadata directory creation, load, link, and cleanup paths.
