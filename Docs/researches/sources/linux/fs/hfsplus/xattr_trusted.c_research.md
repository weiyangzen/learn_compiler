# Research: sources/linux/fs/hfsplus/xattr_trusted.c

## Purpose
This file provides the HFS+ VFS handler for the `trusted.*` extended attribute namespace.

## Important APIs and Data Structures
`hfsplus_xattr_trusted_handler` registers `.prefix = XATTR_TRUSTED_PREFIX` plus get and set callbacks. `hfsplus_trusted_getxattr()` and `hfsplus_trusted_setxattr()` are thin adapters that pass the trusted prefix and prefix length to the common HFS+ xattr backend.

## Control Flow
The VFS xattr layer strips the `trusted.` prefix before invoking the handler callbacks. The callbacks rebuild the complete prefixed name through `hfsplus_getxattr()` or `hfsplus_setxattr()`, which then perform resource-fork checks, attributes-tree lookup or creation, and catalog flag updates in `xattr.c`.

## Dependencies
The file depends on Linux xattr namespace constants, HFS+ inode definitions, and the shared xattr declarations in `xattr.h`. Trusted namespace visibility and permission checks are mainly enforced by the VFS and by `hfsplus_listxattr()` when listing names.

## Integration Points
The handler is referenced by `hfsplus_xattr_handlers[]`, allowing mounted HFS+ filesystems to serve `trusted.*` get/set requests. Its storage format is identical to other prefixed HFS+ xattrs because the complete name is passed to the shared backend.

## Risks
This file intentionally contains no independent policy checks; any change in VFS trusted-xattr permission behavior or list filtering affects it. Prefix handling must remain consistent with `xattr.c` to avoid storing trusted attributes as OS X unprefixed attributes.

## Test and Build Signals
Build coverage requires the HFS+ xattr objects to link against the exported handler. Runtime signals include privileged set/get/list of `trusted.*` attributes and proper filtering from unprivileged list operations.
