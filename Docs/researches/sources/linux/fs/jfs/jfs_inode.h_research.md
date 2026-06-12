# Research: sources/linux/fs/jfs/jfs_inode.h

## Purpose

`jfs_inode.h` declares the public inode, file, export, ioctl, attribute, and address-space interfaces provided by JFS inode code.

## Important APIs/data structures

- Allocation and lookup: `ialloc`, `jfs_iget`.
- Writeback/lifetime: `jfs_commit_inode`, `jfs_write_inode`, `jfs_evict_inode`, `jfs_dirty_inode`, `jfs_free_zero_link`.
- File mapping/truncation: `jfs_get_block`, `jfs_truncate`, `jfs_truncate_nolock`, `jfs_fsync`.
- Attributes/ioctl: `jfs_setattr`, `jfs_fileattr_get`, `jfs_fileattr_set`, `jfs_ioctl`, `jfs_set_inode_flags`.
- Export support: `jfs_get_parent`, `jfs_fh_to_dentry`, `jfs_fh_to_parent`.
- Operation tables: `jfs_aops`, directory/file/symlink inode and file operations, and case-insensitive dentry operations.

## Control flow

The header defines the call surface used by VFS and other JFS modules. VFS operations dispatch into these functions through exported operation tables; internal code can call direct helpers such as `ialloc`, `jfs_commit_inode`, and `jfs_get_block`.

## Dependencies

It forward-declares `struct fid` and relies on kernel declarations for inode, dentry, file, writeback, buffer head, idmap, file attributes, and operation-table structures through includers.

## Integration points

- VFS mount/setup code installs the declared operation tables on inodes and mappings.
- Directory code uses inode helpers for allocation and parent lookup.
- Extent and imap code interact with `jfs_get_block`, writeback, truncate, and commit paths declared here.
- NFS/export code uses the file-handle conversion helpers.

## Risks

- Prototype drift against VFS APIs is common when kernel interfaces evolve, especially idmapped mount and fileattr signatures.
- Operation-table declarations must be defined exactly once elsewhere; missing definitions cause link failures.
- Direct callers must respect locking and transaction expectations of functions like `jfs_commit_inode` and `jfs_truncate_nolock`.

## Test/build signals

- Build signal: successful compilation against the current VFS API and linkage of all declared operation tables.
- Runtime signal: inode lookup, create/delete, writeback, fsync, truncate, exportfs handles, file attribute ioctls, and case-insensitive dentry behavior.
