# Research: sources/linux/fs/hfsplus/xattr.h

## Purpose
This header declares the HFS+ xattr interface shared by namespace handler files, the main xattr implementation, and security-label initialization. It centralizes the VFS handler exports and the prefixed/unprefixed get/set helper signatures.

## Important APIs and Data Structures
The header exposes `hfsplus_xattr_osx_handler`, `hfsplus_xattr_user_handler`, `hfsplus_xattr_trusted_handler`, `hfsplus_xattr_security_handler`, and `hfsplus_xattr_handlers[]`. It declares raw helpers `__hfsplus_setxattr()` and `__hfsplus_getxattr()` for complete on-disk names, prefixed helpers `hfsplus_setxattr()` and `hfsplus_getxattr()`, `hfsplus_listxattr()`, and `hfsplus_init_security()`.

## Control Flow
Callers that already have a full HFS+ xattr name use the double-underscore helpers. Namespace handlers pass the VFS name plus a Linux xattr prefix to the prefixed helpers. Listing is dentry based because the VFS list operation works from dentries. Inode creation calls `hfsplus_init_security()` so LSM-provided security attributes are stored through the same backend.

## Dependencies
The header depends on `<linux/xattr.h>` for `struct xattr_handler`, namespace constants, and xattr callback types. Its concrete implementations require `hfsplus_fs.h`, catalog/attribute B-tree helpers, and Linux security hooks, but those are intentionally not included here.

## Integration Points
`xattr.c` defines the shared helpers and handler table. `xattr_user.c`, `xattr_trusted.c`, and `xattr_security.c` define namespace-specific handlers declared here. Superblock setup can point VFS xattr operations at `hfsplus_xattr_handlers[]`.

## Risks
The split between complete names and prefixed helper calls is easy to misuse: passing a complete name to a prefixed helper would duplicate prefixes, while passing a bare name to an underscore helper would create an unnamespaced OS X-style attribute. Prototype drift would break multiple small handler compilation units.

## Test and Build Signals
Build signals are successful compilation of all HFS+ xattr objects against these prototypes. Runtime signals are namespace handlers dispatching to the expected backend and security initialization storing labels without duplicating prefixes.
