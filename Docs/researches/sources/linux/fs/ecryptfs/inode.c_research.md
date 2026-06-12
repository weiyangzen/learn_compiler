# Research: sources/linux/fs/ecryptfs/inode.c

## Purpose

`inode.c` implements eCryptfs inode operations and most namespace operations. It maps lower inodes to upper inodes, performs lookup with optional encrypted-name translation, creates and initializes encrypted files, forwards metadata operations to the lower filesystem, handles symlinks, truncation, xattrs, ACLs, and file attributes.

## Important APIs/Data Structures

- `ecryptfs_get_inode()` and internal `__ecryptfs_get_inode()` create or find upper inodes keyed by lower inode pointer.
- `ecryptfs_main_iops`, `ecryptfs_dir_iops`, and `ecryptfs_symlink_iops` are the exported inode operation tables.
- `ecryptfs_initialize_file()` prepares a newly created regular file by creating crypto context and writing metadata.
- `ecryptfs_lookup()` translates plaintext upper names to encrypted lower names when filename encryption is enabled, then interposes the lower dentry.
- `__ecryptfs_truncate()` translates upper file sizes into lower encrypted sizes and updates metadata.
- Xattr and ACL helpers forward to the lower dentry/inode and copy attributes back to the upper inode.

## Control Flow

Inode creation starts by rejecting lower inodes from another lower superblock and casefolded directories. The code grabs the lower inode, uses `iget5_locked()` with lower-inode matching, copies lower attributes, assigns file/inode operation tables by mode, and unlocks new inodes when ready.

Lookup encrypts the requested name when mount filename encryption is enabled, performs an unlocked lower lookup, stores the lower dentry in the upper dentry, creates or finds the upper inode, and for regular files probes header/xattr size metadata so upper `i_size` reflects plaintext size. Negative lower dentries become negative upper dentries.

Create first creates the lower file, gets an upper inode for it, then calls `ecryptfs_initialize_file()`. If metadata initialization fails, it unlinks the lower file and fails the new upper inode. Other namespace operations mostly translate upper dentries to lower dentries, call the corresponding `vfs_*` operation, and copy lower attributes back.

Truncation handles expansion by writing one zero byte at the new end so normal write paths fill the gap. Shrink truncation zeroes the remainder of the final upper page, updates encrypted metadata size, and only shrinks the lower file if the encrypted lower size decreases.

## Dependencies

This file depends on Linux VFS namespace, inode, xattr, ACL, and fileattr APIs. It uses lower-object helpers from `ecryptfs_kernel.h`, metadata and filename helpers from `crypto.c`, lower-file reference helpers from `main.c`, and lower write helpers from address-space/lower I/O code outside this work item.

## Integration Points

`main.c` uses `ecryptfs_get_inode()` to create the root inode during mount. `file.c` depends on operation tables assigned here. `crypto.c` depends on xattr helpers and truncate/metadata integration. The lower filesystem is integrated through `vfs_create`, `vfs_link`, `vfs_unlink`, `vfs_symlink`, `vfs_mkdir`, `vfs_rmdir`, `vfs_mknod`, `vfs_rename`, `notify_change`, xattr, ACL, and fileattr forwarding.

## Risks

The file is highly sensitive to lower/upper size translation. Mistakes in `upper_size_to_lower_size()` or metadata updates can corrupt encrypted files or leave stale plaintext size. Filename encryption must be used consistently across lookup, symlink creation, readlink, and readdir. The snapshot contains duplicate comment/assignment lines around create and rename, suggesting local source duplication that should be treated as a compile/review risk. Casefolded lower directories and idmapped semantics are explicitly unsupported.

## Test/Build Signals

Build signals include compatibility with current VFS inode operation prototypes, xattr handler prototypes, ACL helpers, and rename locking APIs. Runtime coverage should include lookup of existing encrypted files, create failure cleanup, hardlink/symlink/readlink with filename encryption, mkdir/rmdir/mknod/rename, truncate grow and shrink, setattr metadata-only changes, xattr get/set/remove/list, ACL propagation, fileattr propagation, and lower attribute synchronization after operations.
