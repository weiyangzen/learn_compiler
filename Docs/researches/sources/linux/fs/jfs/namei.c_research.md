# Research: sources/linux/fs/jfs/namei.c

## Purpose
`namei.c` implements JFS VFS namespace operations for directories: create, lookup, link, unlink, symlink, mkdir, rmdir, rename, mknod, NFS file-handle lookup, directory file operations, and OS/2 case-insensitive dentry handling.

## Important APIs and Data Structures
The main operation tables are `jfs_dir_inode_operations`, `jfs_dir_operations`, and `jfs_ci_dentry_operations`. Entry points include `jfs_create`, `jfs_mkdir`, `jfs_rmdir`, `jfs_unlink`, `jfs_link`, `jfs_symlink`, `jfs_rename`, `jfs_mknod`, `jfs_lookup`, `jfs_fh_to_dentry`, `jfs_fh_to_parent`, and `jfs_get_parent`.

Important local structures include `struct component_name` for Unicode-normalized names, `struct btstack` for directory tree search/insertion, inode arrays passed to `txCommit`, and transaction blocks (`struct tblock`) used to record create/delete intent.

## Control Flow
Create-like operations initialize quotas, convert the dentry name with `get_UCSname`, allocate the inode before searching the directory to avoid blocking while holding dtree pages, begin a transaction, lock parent and child commit mutexes, initialize ACL/security state, search with `dtSearch`, insert with `dtInsert`, set inode operations, mark dirty inodes, and commit.

Unlink and rmdir delete the directory entry with `dtDelete`, update link counts and timestamps, and commit. When a non-directory reaches zero links, `commitZeroLink` frees EA/ACL descriptors and starts persistent-map truncation through `xtTruncate_pmap`; later loops continue truncation in synchronous transactions until complete. `jfs_free_zero_link` performs working-map cleanup after the last reference.

Rename first validates source and destination directory entries against expected inode numbers, handles replacement rules, locks all participating commit mutexes in VFS-safe nesting order, modifies or inserts the destination entry, deletes the source entry, updates directory parent (`..`) metadata for moved directories, then commits and completes any deferred zero-link truncation.

Lookup converts the name, searches the JFS directory tree, loads the inode with `jfs_iget`, and returns `d_splice_alias`. Case-insensitive dentry operations hash and compare names via `tolower`, and revalidate negative dentries conservatively for create/rename intents.

## Dependencies
This file depends on Linux VFS namei, exportfs, quota, and locking primitives. JFS dependencies include directory tree operations (`dtSearch`, `dtInsert`, `dtDelete`, `dtModify`, `dtEmpty`, `dtInitRoot`), inode allocation/loading, transactions, xtree truncation/initialization, xattrs/security/ACLs, metapages, dmap, and debug logging.

## Integration Points
The operation tables are installed on JFS directory inodes and are reached by VFS path operations. `super.c` references the NFS export helpers through `jfs_export_operations` and enables `jfs_ci_dentry_operations` for OS/2-style mounts. `symlink.c` provides symlink inode operation tables assigned by `jfs_symlink`.

## Risks
Correctness depends on transaction abort/commit paths releasing pinned directory pages and cleaning newly allocated inodes. Zero-link cleanup can span multiple transactions, requiring synchronous commits to avoid timing problems. Rename has several cross-directory and replacement link-count cases. Case-insensitive revalidation intentionally drops some negative dentries, which affects lookup/create behavior.

## Test/Build Signals
Build signals are successful VFS operation-table compilation and availability of referenced JFS directory/transaction helpers. Runtime signals include file and directory creation/removal, hard links, symlinks above and below inline size, cross-directory rename, replacement rename, NFS export handle lookup, OS/2 case-insensitive lookup, quota initialization, and zero-link cleanup with open unlinked files.
