# Research: sources/linux/fs/squashfs/squashfs_fs_i.h

## Purpose
Defines SquashFS per-inode private state layered around the VFS inode.

## Important APIs/Data Structures
- `struct squashfs_inode_info` stores start block, metadata offset, xattr location/count/size, parent inode, and a union of regular-file fragment/block-list fields or directory-index fields.
- `squashfs_i()` converts `struct inode *` to the containing SquashFS private inode.

## Control Flow
No standalone runtime control flow exists. Fields are populated by `inode.c` and read later by file, directory, lookup, symlink, export, and xattr code.

## Dependencies
Depends on VFS `struct inode`, `u64`, and container macros available to including files.

## Integration Points
`super.c` allocates these objects from the SquashFS inode cache. `inode.c` fills fields based on inode type. `file.c`, `dir.c`, `namei.c`, `symlink.c`, `export.c`, and `xattr.c` consume them.

## Risks
The anonymous union saves space but means directory and regular-file fields overlap; code must only read fields valid for the inode type. Missing initialization can surface as invalid block reads or incorrect parent/xattr behavior.

## Test/Build Signals
Runtime tests across inode types validate the field initialization contract. Kmem cache sizing in `super.c` must match this structure.
