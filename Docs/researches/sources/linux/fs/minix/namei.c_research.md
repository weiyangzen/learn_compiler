# Research: sources/linux/fs/minix/namei.c

## Purpose

This file implements Minix directory inode operations: lookup, create, mknod, tmpfile, symlink, hardlink, mkdir, unlink, rmdir, and rename. It adapts generic VFS namei operations to Minix-specific inode allocation and directory-entry manipulation helpers.

## Important APIs and Data Structures

- `minix_dir_inode_operations` is the exported inode operation table for directories.
- `minix_lookup()` resolves a dentry name to an inode number with `minix_inode_by_name()` and loads it with `minix_iget()`.
- `minix_mknod()`, `minix_create()`, and `minix_tmpfile()` allocate new inodes with `minix_new_inode()` and initialize operations with `minix_set_inode()`.
- `minix_symlink()` stores the symlink body through `page_symlink()`.
- `minix_link()` increments the target inode link count and adds a directory entry.
- `minix_mkdir()` creates a directory inode, initializes `.` and `..` through `minix_make_empty()`, and updates parent/child link counts.
- `minix_unlink()`, `minix_rmdir()`, and `minix_rename()` update directory entries and link counts.
- `add_nondir()` is a shared helper for non-directory creation and hardlink insertion.

## Control Flow

Lookup first enforces the filesystem name length from `struct minix_sb_info`. It then asks the directory layer for an inode number and splices a loaded inode into the dcache with `d_splice_alias()`.

Creation-like operations allocate an inode, call `minix_set_inode()` so VFS operation tables match the mode, mark the inode dirty, and call `add_nondir()` or directory-specific setup. `add_nondir()` creates the directory entry with `minix_add_link()` and instantiates the dentry. On failure, it drops the new inode link count and releases the inode.

Removal validates link-count invariants before changing directories. `minix_unlink()` finds the directory entry, deletes it, releases the mapped folio, updates ctime from the directory, and decrements the target link count. `minix_rmdir()` also requires an empty directory and adjusts parent and child directory link counts.

Rename locates the old entry, optionally locates the old directory's `..` entry, handles replacement or new-target cases, updates target entries with `minix_set_link()` or `minix_add_link()`, deletes the old entry, marks the old inode dirty, and fixes `..` and directory link counts for cross-directory moves.

## Dependencies

This file depends on declarations from `minix.h` and on VFS dentry, inode, folio, and idmap APIs. Directory-entry helper implementations are outside the listed files and are treated here as dependencies: `minix_find_entry()`, `minix_add_link()`, `minix_delete_entry()`, `minix_make_empty()`, `minix_empty_dir()`, `minix_set_link()`, `minix_dotdot()`, and `minix_inode_by_name()`.

## Integration Points

- `inode.c` installs `minix_dir_inode_operations` for directory inodes in `minix_set_inode()`.
- VFS mutation paths in `fs/namei.c` call these methods through `dir->i_op`.
- `minix_symlink()` depends on the address-space operations installed by `minix_set_inode()` so `page_symlink()` can write the link body.
- `minix_getattr()` from `inode.c` is attached to directory operations for stat support.

## Risks

- Link-count handling is delicate in `mkdir`, `rmdir`, `link`, and `rename`; missed rollback causes fsck-visible corruption.
- `rename()` must maintain `..` when moving directories across parents and must reject unsupported flags beyond `RENAME_NOREPLACE`.
- Directory-entry folios returned by helpers must be released with `folio_release_kmap()` on all paths that mapped them.
- Minix name-length limits differ by superblock variant; lookup rejects long names, while create flows rely on VFS and directory helpers to preserve the same contract.
- Corrupt zero link counts are treated as filesystem corruption and reported with `minix_error_inode()`.

## Test and Build Signals

- Build confirms `minix_dir_inode_operations` matches current VFS operation signatures, including `struct mnt_idmap` arguments.
- Functional tests should cover create, mknod, tmpfile, symlink, hardlink, mkdir/rmdir, unlink, rename within one directory, cross-directory rename, and replacement rename.
- Negative tests should cover names longer than `s_namelen`, non-empty `rmdir`, corrupted link counts, unsupported rename flags, too-long symlink targets, and invalid device numbers.
- Filesystem checks after directory mutations should confirm `.` and `..`, link counts, and directory entries remain consistent.
