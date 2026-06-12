# Research: sources/linux/fs/jffs2/xattr_user.c

## Purpose
This file implements the `user.*` xattr namespace adapter for JFFS2. It maps VFS user xattr operations to the common JFFS2 xattr implementation with `JFFS2_XPREFIX_USER`.

## Important APIs/Data Structures
The main exported object is `jffs2_user_xattr_handler`, a `struct xattr_handler` with `.prefix = XATTR_USER_PREFIX`, `.get`, and `.set`. The local callbacks are `jffs2_user_getxattr` and `jffs2_user_setxattr`.

## Control Flow
VFS get operations enter `jffs2_user_getxattr`, which forwards the inode, suffix name, destination buffer, and size to `do_jffs2_getxattr`. Set operations enter `jffs2_user_setxattr`, which forwards the inode, suffix name, value buffer, size, and xattr flags to `do_jffs2_setxattr`.

## Dependencies
The wrapper depends on Linux xattr and filesystem headers, JFFS2 prefix constants, and `nodelist.h` for common declarations. It does not implement its own storage, locking, or validation.

## Integration Points
`xattr.c` registers this handler in `jffs2_xattr_handlers` and uses it to generate listxattr prefixes. The common implementation handles all flash reservation, xattr lookup, cache load, creation, replacement, and deletion behavior.

## Risks
Because the file is intentionally thin, mistakes would mainly be wrong prefix mapping, missing callback wiring, or incorrect propagation of VFS flags. Namespace-specific mount options or policy are not represented here.

## Test/Build Signals
Build coverage requires `CONFIG_JFFS2_FS_XATTR`. Functional tests should cover `user.*` create, replace, read, delete via null value, list output prefixing, and error propagation for oversized values or missing names.
