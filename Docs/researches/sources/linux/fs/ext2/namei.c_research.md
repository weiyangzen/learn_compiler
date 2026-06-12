# Research: sources/linux/fs/ext2/namei.c

## Purpose
This file implements ext2 pathname and directory inode operations. It connects VFS create/lookup/link/unlink/symlink/mkdir/rmdir/mknod/rename/tmpfile calls to ext2 inode allocation and directory-entry primitives.

## Important APIs/Data Structures
- `ext2_dir_inode_operations` is the main directory inode operation table.
- `ext2_special_inode_operations` supplies common operations for special files.
- `ext2_lookup()` resolves a dentry by finding an ext2 directory entry and loading the inode with `ext2_iget()`.
- `ext2_get_parent()` resolves `..` for export/reconnect users.
- `ext2_add_nondir()` links a non-directory inode into a directory and instantiates the dentry or discards the new inode on failure.
- Operation helpers include `ext2_create()`, `ext2_tmpfile()`, `ext2_mknod()`, `ext2_symlink()`, `ext2_link()`, `ext2_mkdir()`, `ext2_unlink()`, `ext2_rmdir()`, and `ext2_rename()`.

## Control Flow
Create-like operations initialize quotas on the parent, allocate a new inode with `ext2_new_inode()`, assign the appropriate operation/address-space tables, mark the inode dirty, add a directory link, and instantiate the dentry. Symlink creation chooses a fast symlink stored in `i_data` when the target fits, otherwise configures slow symlink operations and writes a page-backed symlink.

Lookup rejects overlong names, asks `dir.c` for the inode number, loads the inode, translates stale deleted-inode references into filesystem errors, and returns `d_splice_alias()`. Link increments ctime/link count and adds another directory entry. Unlink deletes the entry and decrements link count. Rmdir first verifies emptiness, then unlinks and decrements both child and parent directory links.

Rename supports only `RENAME_NOREPLACE`. It locates the old entry, optionally locates the old directory's `..`, replaces an existing target or adds a new target link, updates ctimes/link counts, deletes the old entry, and rewrites `..` if a directory moved across parents.

## Dependencies
The file depends on pagemap, quota operations, `ext2.h`, `xattr.h`, and `acl.h`. It uses directory primitives from `dir.c`, inode allocation from `ialloc.c`, inode loading and file op setup from `inode.c`, and xattr/ACL/fileattr hooks installed in operation tables.

## Integration Points
- VFS calls the operation tables for pathname operations on ext2 directories and special files.
- `exportfs`-style parent lookup uses `ext2_get_parent()`.
- Directory layout is deliberately delegated to `dir.c`; this file handles VFS semantics, quota setup, inode operations, and link counts.
- Regular file operation tables come from `file.c` through `ext2_set_file_ops()`.

## Risks
- Link-count handling is subtle for mkdir, rmdir, rename over existing directories, and cross-directory rename.
- Failure paths must discard newly allocated inodes and undo parent link increments to avoid leaks or inconsistent nlink counts.
- Fast symlink storage in `i_data` depends on target length; slow symlink fallback must clean up on `page_symlink()` failure.
- Rename races and replacement semantics depend on VFS locking; this implementation rejects unsupported flags and assumes parent/target locking from VFS.
- Stale inode references from directory entries are treated as corruption to avoid exposing deleted inodes.

## Test/Build Signals
- VFS operation tests should cover create, lookup, tmpfile, mknod, fast/slow symlink, hard link, unlink, mkdir, rmdir, rename within and across directories, and rename over existing files/directories.
- Error-path tests should inject quota failures, inode allocation failures, directory add failures, non-empty rmdir targets, and stale inode numbers.
- Export parent tests should verify `ext2_get_parent()` returns the `..` inode correctly.
- Feature tests should verify xattr/ACL/fileattr hooks remain present in operation tables when configured.
