# Research: sources/linux/fs/hfs/dir.c

## Purpose
Provides Linux VFS directory operations for HFS: lookup, readdir, create, mkdir, unlink/rmdir, rename, and directory release cleanup.

## Important APIs/Data Structures
Exports `hfs_dir_operations` and `hfs_dir_inode_operations`. File-local handlers include `hfs_lookup()`, `hfs_readdir()`, `hfs_create()`, `hfs_mkdir()`, `hfs_remove()`, and `hfs_rename()`. `struct hfs_readdir_data` tracks an open directory iterator key for stable positions during catalog deletion.

## Control Flow
Lookup builds a catalog key from parent inode and dentry name, reads a catalog record, and instantiates an inode. Readdir emits synthetic `.` and `..`, seeks through catalog records under the directory parent CNID, converts names with `hfs_mac2asc()`, and stores the last key when userspace stops early. Create/mkdir allocate a new inode, create catalog records, instantiate the dentry, and dirty the inode. Remove validates empty directories and CNID counters, deletes catalog records, clears links, and truncates file data through inode deletion. Rename removes an existing destination, moves catalog records, then updates the inode's cached catalog key.

## Dependencies
Depends on catalog APIs, B-tree search helpers, inode allocation/deletion/setattr, dentry splicing, and HFS-specific open-directory locks.

## Integration Points
Assigned to directory inodes in `inode.c`; called directly by the VFS. Catalog deletion uses the open readdir list populated here.

## Risks
Directory `i_size` is treated as entry count plus synthetic entries, so catalog count corruption can break iteration. Rename supports only `RENAME_NOREPLACE` semantics after pre-removing a positive destination.

## Test/Build Signals
Functional signals are VFS operations on mounted HFS volumes: lookup, `ls`, create, mkdir, unlink, rmdir, and rename. No local unit tests cover this file.
