# Research: sources/linux/fs/xfs/xfs_iops.c

## Purpose
This file implements XFS VFS inode operations and Linux inode setup. It handles create, tmpfile, lookup, link, unlink, symlink, rename, getattr, setattr, timestamp updates, fiemap, ACL/security initialization, DAX flag propagation, and per-inode operation table assignment.

## Important APIs and Data Structures
Public functions include `xfs_inode_init_security`, `xfs_vn_setattr_size`, `xfs_diflags_to_iflags`, `xfs_setup_inode`, `xfs_setup_iops`, `xfs_get_atomic_write_min`, `xfs_get_atomic_write_max`, and `xfs_get_atomic_write_max_opt`. Internal operation tables include `xfs_inode_operations`, `xfs_dir_inode_operations`, `xfs_dir_ci_inode_operations`, and `xfs_symlink_inode_operations`. Important structures include `struct inode`, `struct dentry`, `struct xfs_inode`, `struct xfs_icreate_args`, `struct xfs_name`, `struct iattr`, and `struct kstat`.

## Control Flow
Create paths call `xfs_generic_create`, prepare device numbers and ACLs, decide whether initial xattr forks are likely needed, create the XFS inode, initialize security and ACL xattrs, set VFS operations, and instantiate or attach tmpfile dentries. Directory operations translate dentries to `xfs_name` and delegate to XFS create/link/remove/symlink/rename/lookup primitives. `getattr` fills stat data, DIO alignment, birth time, and atomic write limits. `setattr` separates size changes from nonsize changes; size changes break layouts, zero exposed ranges, update page cache size, write dirty pre-EOF data, log the new disk size, truncate extents if shrinking, and commit. Nonsize changes allocate quota resources, update ownership/mode/timestamps, and adjust ACLs after commit.

## Dependencies
The file depends on XFS inode, directory, symlink, quota, transaction, bmap, iomap, xattr, ACL, security, file operations, zoned allocation, trace, and error helpers. It also depends on VFS APIs for dentries, inode operation tables, idmapped mount ownership conversion, statx, lazytime, fiemap, DAX, and page-cache/truncate coordination.

## Integration Points
`xfs_setup_inode` initializes Linux inode state from XFS inode state during iget or new inode creation. `xfs_setup_iops` chooses regular, directory, case-insensitive directory, symlink, or special inode operation tables. `xfs_fileattr_get` and `xfs_fileattr_set` from `xfs_ioctl.c` are installed as VFS fileattr callbacks. Fiemap delegates to `xfs_read_iomap_ops` or `xfs_xattr_iomap_ops`.

## Risks
Setattr and truncate paths have crash-consistency and stale-data exposure risks; they must zero newly exposed bytes and log disk size in the right order. Quota changes must allocate and release dquots correctly around transactions. DAX state can only be enabled at inode initialization, so flag changes require cache-drop preparation elsewhere. Case-insensitive dentries, tmpfile link counts, ACL/security rollback, and metadata-private inodes all have subtle VFS semantics.

## Test and Build Signals
Build signals include VFS, ACL, security, iomap, DAX, quota, and zoned configuration coverage. Runtime signals include xfstests for create/mkdir/mknod/tmpfile, symlink/readlink, lookup and case-insensitive lookup, rename/link/unlink, chmod/chown/truncate, lazytime, fiemap, statx DIO and atomic write fields, DAX inode setup, and crash-recovery tests for truncate ordering.
