# Research: sources/linux/include/linux/fileattr.h

## Purpose
This header defines the VFS-level merged representation for legacy inode flags and XFS-style extended file attributes.

## Important APIs/Data Structures
`struct file_kattr` stores `flags`, `fsx_xflags`, extent size, nextents, project id, CoW extent size, and validity selectors. Flag masks include `FS_COMMON_FL`, `FS_XFLAG_COMMON`, `FS_XFLAGS_MASK`, and read-only/value/dir-only/misc subsets. APIs include `copy_fsxattr_to_user`, `fileattr_fill_xflags`, `fileattr_fill_flags`, `fileattr_has_fsx`, `vfs_fileattr_get`, `vfs_fileattr_set`, and ioctl helpers for flags and fsxattr.

## Control Flow
Ioctl handlers convert userspace requests into `file_kattr`, VFS helpers validate and dispatch to filesystem implementations, and conversion helpers synchronize overlapping flag representations.

## Dependencies
This header relies on filesystem flag macros, `struct file`, `struct dentry`, `struct mnt_idmap`, and userspace `struct fsxattr` declarations from surrounding VFS headers.

## Integration Points
Ext-family flag ioctls, XFS-style `FS_IOC_FSGETXATTR`/`FS_IOC_FSSETXATTR`, project quotas, DAX, verity, and immutable/append-only semantics integrate through this contract.

## Risks
Incorrect overlap conversion can lose flags or allow setting read-only attributes. Project-id and DAX changes also have filesystem-specific policy constraints.

## Test/Build Signals
Build signals are VFS ioctl and filesystem attribute implementations. Runtime signals include get/set flags, fsxattr, project-id, immutable/append, verity, and DAX attribute tests.
