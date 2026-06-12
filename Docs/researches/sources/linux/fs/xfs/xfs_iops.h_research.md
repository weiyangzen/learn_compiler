# Research: sources/linux/fs/xfs/xfs_iops.h

## Purpose
This header declares XFS inode operation helpers that are shared outside `xfs_iops.c`, including inode setup, security initialization, setattr sizing, VFS xattr listing, DAX/flag propagation, and atomic write limit reporting.

## Important APIs and Data Structures
The header forward declares `struct xfs_inode` and declares `xfs_vn_listxattr`, `xfs_vn_setattr_size`, `xfs_inode_init_security`, `xfs_setup_inode`, `xfs_setup_iops`, `xfs_diflags_to_iflags`, `xfs_get_atomic_write_min`, `xfs_get_atomic_write_max`, and `xfs_get_atomic_write_max_opt`.

## Control Flow
There is no executable control flow in this header. It provides the prototypes that let inode cache, xattr, ioctl/statx, and VFS integration code call into inode-operation logic.

## Dependencies
The declarations depend on Linux VFS types such as `struct dentry`, `struct inode`, `struct iattr`, `struct mnt_idmap`, and `struct qstr`, plus XFS inode definitions supplied by including C files.

## Integration Points
`xfs_iops.c` implements the declarations. Other XFS files use these helpers to finish inode initialization, apply inode flags after ioctl attribute changes, initialize security xattrs for new files, and report atomic write limits.

## Risks
Prototype drift would break callers at build time. Because `xfs_diflags_to_iflags` controls VFS-visible immutable, append, sync, noatime, and DAX flags, callers must pass the correct initialization state.

## Test and Build Signals
Build signals include successful compilation of inode setup, xattr, and ioctl code against this header. Runtime signals are indirect through inode creation, security labeling, chmod/chown/truncate, fileattr changes, and statx atomic-write reporting.
