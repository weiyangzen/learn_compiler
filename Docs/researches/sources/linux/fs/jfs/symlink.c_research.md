# Research: sources/linux/fs/jfs/symlink.c

## Purpose
`symlink.c` defines the inode operation tables for JFS symbolic links. It separates fast inline symlinks from regular page-cache-backed symlinks while sharing JFS setattr and xattr listing behavior.

## Important APIs and Data Structures
The file exports two `const struct inode_operations` objects: `jfs_fast_symlink_inode_operations` and `jfs_symlink_inode_operations`. Fast symlinks use `.get_link = simple_get_link`; non-inline symlinks use `.get_link = page_get_link`. Both use `jfs_setattr` and `jfs_listxattr`.

## Control Flow
There is no dynamic control flow in this file. The behavior is table-driven: `namei.c` assigns `jfs_fast_symlink_inode_operations` when a symlink target fits in the inode inline area and assigns `jfs_symlink_inode_operations` when the target is stored in file data blocks.

## Dependencies
The file depends on Linux VFS inode operation definitions and JFS inode/xattr declarations from `jfs_incore.h`, `jfs_inode.h`, and `jfs_xattr.h`.

## Integration Points
`jfs_symlink` in `namei.c` chooses one of these operation tables during symlink creation. VFS symlink resolution calls the `.get_link` method later. Attribute changes and xattr listing route to common JFS inode and xattr code.

## Risks
Correctness relies on the selected operation table matching where `namei.c` stored the symlink target. Using `simple_get_link` for a non-inline symlink or `page_get_link` for an inline-only symlink would break path resolution. Xattr listing must remain valid for both symlink forms.

## Test/Build Signals
Build signals are resolution of `simple_get_link`, `page_get_link`, `jfs_setattr`, and `jfs_listxattr`. Runtime signals include creating and reading short inline symlinks, longer extent-backed symlinks, changing symlink metadata, and listing symlink xattrs.
