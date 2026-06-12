# Research: sources/linux/fs/jffs2/symlink.c

## Purpose
`symlink.c` defines the Linux inode operations table for JFFS2 symlinks.

## Important APIs And Data Structures
- `jffs2_symlink_inode_operations` is a `const struct inode_operations`.
- It wires `.get_link` to `simple_get_link`, `.setattr` to `jffs2_setattr`, and `.listxattr` to `jffs2_listxattr`.

## Control Flow
This file contains no executable control flow beyond static operation dispatch by the VFS. Symlink target caching is performed elsewhere during inode read; `simple_get_link` returns the already stored inode link target.

## Dependencies
- Includes `nodelist.h`, which supplies declarations for JFFS2 inode and xattr helpers.
- Depends on Linux VFS symlink handling via `simple_get_link`.

## Integration Points
- Declared in `os-linux.h` and selected by inode setup code outside this file.
- Depends on `readinode.c` caching symlink target data in `f->target` for fast link following.
- Shares setattr and listxattr behavior with other inode types through common JFFS2 helpers.

## Risks
- Correct link resolution depends on inode initialization having set the symlink body as the simple link target.
- This table intentionally has no custom permission or getxattr logic; behavior is inherited from common VFS/JFFS2 helpers.

## Test And Build Signals
- Build detects signature drift for `struct inode_operations` fields such as `.get_link`.
- Tests should create symlinks, read links after remount, change symlink metadata, and list xattrs.
