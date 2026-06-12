# Research: sources/linux/fs/orangefs/symlink.c

## Purpose

This file defines the OrangeFS symlink inode operation table. It wires symlink VFS operations to generic symlink access and OrangeFS-specific attribute, xattr, permission, and time-update handlers.

## Important APIs/Data Structures

- `orangefs_symlink_inode_operations` is the exported `struct inode_operations` instance for symlink inodes.
- `.get_link = simple_get_link` reads the cached symlink target from the inode.
- `.setattr`, `.getattr`, `.listxattr`, `.permission`, and `.update_time` point to OrangeFS VFS helpers declared through the included OrangeFS headers.

## Control Flow

There is no local control flow beyond the operation table. Runtime behavior enters this file only through VFS dispatch. Link reading uses `simple_get_link`, which depends on other OrangeFS code having populated `inode->i_link`. Attribute and xattr calls are delegated to shared OrangeFS handlers.

## Dependencies

The file includes `protocol.h`, `orangefs-kernel.h`, and `orangefs-bufmap.h`. It depends on symlink target setup in the OrangeFS getattr path and on shared inode operation helpers for setattr, getattr, xattr listing, permission checks, and timestamp updates.

## Integration Points

The inode creation/getattr path assigns symlink inode operations so VFS can call this table. `orangefs_inode_getattr()` stores symlink targets in the OrangeFS inode private `link_target` buffer and points `inode->i_link` at it, which makes `.get_link` effective. `xattr.c` provides the `.listxattr` target.

## Risks

The table is small but depends on correct symlink target lifetime elsewhere. If a symlink inode is used before `i_link` is populated, `simple_get_link` would not have meaningful target data. Symlink xattr behavior also depends on shared xattr code, which rejects some symlink getxattr paths.

## Test/Build Signals

Build signals require all referenced OrangeFS helper symbols to be declared. Runtime signals include creating or looking up symlinks, reading link targets, listing symlink xattrs where supported, permission checks on symlink operations, and getattr returning symlink size/target data.
