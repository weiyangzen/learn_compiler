# Research: sources/linux/fs/jffs2/xattr_trusted.c

## Purpose
This file implements the `trusted.*` xattr namespace adapter for JFFS2. It is a thin VFS handler layer that maps trusted xattr operations onto the common JFFS2 xattr engine with `JFFS2_XPREFIX_TRUSTED`.

## Important APIs/Data Structures
The important exported object is `jffs2_trusted_xattr_handler`, a `struct xattr_handler` with `.prefix = XATTR_TRUSTED_PREFIX`, `.get`, `.set`, and `.list` callbacks. The callback functions are `jffs2_trusted_getxattr`, `jffs2_trusted_setxattr`, and `jffs2_trusted_listxattr`.

## Control Flow
The get callback forwards the inode, bare xattr name, buffer, and size to `do_jffs2_getxattr`. The set callback forwards the inode, name, value buffer, size, and VFS flags to `do_jffs2_setxattr`. Listing is allowed only when `capable(CAP_SYS_ADMIN)` succeeds, matching trusted namespace visibility expectations.

## Dependencies
The file depends on Linux xattr definitions, capability checks, JFFS2 prefix constants, MTD/JFFS2 headers, and `nodelist.h` for the common JFFS2 xattr declarations.

## Integration Points
`xattr.c` includes `&jffs2_trusted_xattr_handler` in `jffs2_xattr_handlers` and uses the handler from `jffs2_xattr_prefix` when formatting listxattr output for trusted entries.

## Risks
The file deliberately ignores the dentry and idmap parameters except for list permission checks; any future namespace-specific policy would need to be added here. Visibility relies entirely on `capable(CAP_SYS_ADMIN)`, while get/set authorization is delegated to the VFS xattr framework and common JFFS2 implementation.

## Test/Build Signals
Build coverage requires `CONFIG_JFFS2_FS_XATTR`. Runtime signals include successful `trusted.*` get/set round-trips for privileged callers, list visibility only for callers with `CAP_SYS_ADMIN`, and correct error propagation from the shared xattr implementation.
