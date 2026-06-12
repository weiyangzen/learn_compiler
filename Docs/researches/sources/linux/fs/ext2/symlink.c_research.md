# Research: sources/linux/fs/ext2/symlink.c

## Purpose
This file defines ext2 inode operations for regular and fast symbolic links. The actual symlink body resolution is delegated to generic VFS helpers.

## Important APIs and Data Structures
It exports `ext2_symlink_inode_operations` for page-backed symlinks and `ext2_fast_symlink_inode_operations` for inline fast symlinks. Both operation tables wire `getattr`, `setattr`, and `listxattr`; only the `get_link` helper differs (`page_get_link` versus `simple_get_link`).

## Control Flow
When VFS follows or inspects a symlink inode, it calls the relevant `inode_operations` table selected during inode setup. Slow symlinks fetch target data through pagecache, while fast symlinks expose the target stored directly in the inode body.

## Dependencies
The file depends on `ext2.h` for ext2 inode helpers and `xattr.h` for `ext2_listxattr`. It also depends on generic VFS symlink helpers supplied by the kernel.

## Integration Points
Ext2 inode loading or creation code assigns one of these operation tables based on symlink storage format. Attribute and xattr requests flow back into common ext2 setattr/getattr and xattr code.

## Risks
The operation table choice must match the inode's symlink storage, or symlink target reads can interpret the wrong storage. `listxattr` is `NULL` when xattr support is disabled through `xattr.h`, so callers must tolerate feature-gated behavior.

## Test and Build Signals
Build coverage requires ext2 with and without xattr support. Runtime checks should create and read both short fast symlinks and longer page-backed symlinks, then verify `stat`, `chmod`/attribute updates, and xattr listing behavior.
