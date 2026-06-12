# Research: sources/linux/fs/hfsplus/xattr_user.c

## Purpose
This file provides the HFS+ VFS handler for the `user.*` extended attribute namespace.

## Important APIs and Data Structures
`hfsplus_xattr_user_handler` registers the user namespace prefix and callback functions. `hfsplus_user_getxattr()` and `hfsplus_user_setxattr()` call the common HFS+ xattr helpers with `XATTR_USER_PREFIX` and `XATTR_USER_PREFIX_LEN`.

## Control Flow
The VFS dispatches user xattr operations to this handler with a suffix name. The handler reconstructs the full `user.<name>` key and delegates all storage behavior to `xattr.c`, including attributes-tree creation, inline value storage, Finder Info exclusion, and catalog flag updates.

## Dependencies
The file depends on Linux xattr constants, HFS+ filesystem definitions, and `xattr.h`. Actual persistence depends on the HFS+ attributes B-tree and catalog helpers implemented elsewhere in the HFS+ filesystem.

## Integration Points
The handler is part of `hfsplus_xattr_handlers[]` and is used by generic VFS `getxattr(2)` and `setxattr(2)` paths for `user.*` names. It shares the same backend with security, trusted, and OS X namespace handlers.

## Risks
The file does not perform additional mount-option or inode-mode policy checks, so behavior is governed by VFS xattr policy and backend support. Incorrect prefix length or prefix constant changes would store names under the wrong namespace.

## Test and Build Signals
Build signals are successful linking of the handler into HFS+. Runtime signals include setting, reading, replacing, listing, and deleting `user.*` attributes on regular HFS+ inodes, plus receiving `-EOPNOTSUPP` on unsupported resource-fork inodes.
