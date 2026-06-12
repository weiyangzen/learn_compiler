# Research: sources/linux/fs/ntfs3/namei.c

## Purpose
This file implements NTFS3 VFS name and directory inode operations. It converts Linux names to NTFS filename directory entries, performs lookup/create/link/unlink/symlink/mkdir/rmdir/mknod/rename dispatch, exposes parent lookup for export support, and provides NTFS case-insensitive dentry hashing and comparison.

## Important APIs and Data Structures
The main helper is `fill_name_de()`, which formats a `struct NTFS_DE` containing an `ATTR_FILE_NAME` key. Operation tables exported here are `ntfs_dir_inode_operations`, `ntfs_special_inode_operations`, and `ntfs_dentry_ops`. VFS callbacks include `ntfs_lookup()`, `ntfs_create()`, `ntfs_mknod()`, `ntfs_link()`, `ntfs_unlink()`, `ntfs_symlink()`, `ntfs_mkdir()`, `ntfs_rmdir()`, `ntfs_rename()`, `ntfs3_get_parent()`, `ntfs_d_hash()`, and `ntfs_d_compare()`.

## Control Flow
Lookup converts the dentry name to UTF-16, locks the directory, searches the directory index, and splices the resulting inode alias. Creation-like operations delegate to `ntfs_create_inode()` with the requested mode and optional symlink target. Link and unlink paths acquire directory/inode locks, update link counts and timestamps, and delegate NTFS record/index mutation to inode helpers. Rename optionally unlinks an existing target, formats old and new NTFS directory entries, locks source, target, and moved inode state, calls `ni_rename()`, then updates timestamps and syncs dirsync inodes.

## Dependencies
The file depends on VFS inode/dentry APIs, NLS conversion, NTFS name comparison/upcase tables, inode creation/link/unlink helpers from `inode.c`, directory search helpers, ACL/xattr/stat/fiemap callbacks, and mount options stored in `struct ntfs_sb_info`. It also uses forced-shutdown and bad-inode checks before mutating metadata.

## Integration Points
This is the operation table installed on directory and special inodes by `inode.c`. Directory entry formatting feeds index insertion, deletion, and rename paths. Dentry operations plug NTFS case-insensitive behavior into the Linux dcache. `ntfs3_get_parent()` supports parent resolution by reading `ATTR_NAME` home references.

## Risks
Name conversion and case-folding must match NTFS collation or dcache lookup can disagree with on-disk indexes. Rename has several lock combinations and target-unlink behavior, so ordering and cleanup are important. `fill_name_de()` writes into caller-provided PATH_MAX buffers and assumes enough space for maximum NTFS names. Fast ASCII hash/compare paths must fall back correctly for non-ASCII names and current upcase tables.

## Test and Build Signals
Build coverage requires NTFS3 VFS, ACL, xattr, and fiemap dependencies. Runtime signals include case-insensitive lookup, non-ASCII names, hard-link limits, create/mknod/mkdir/symlink, unlink and rmdir on non-empty directories, same-directory and cross-directory rename, rename-over-existing target, export parent lookup, dcache hash/compare consistency, and forced-shutdown or bad-inode mutation rejection.
