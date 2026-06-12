# Research: sources/linux/fs/hfsplus/xattr_security.c

## Purpose
This file implements the HFS+ `security.*` xattr namespace and initializes security labels supplied by Linux security modules when new inodes are created.

## Important APIs and Data Structures
`hfsplus_xattr_security_handler` is the VFS xattr handler for `XATTR_SECURITY_PREFIX`. `hfsplus_security_getxattr()` and `hfsplus_security_setxattr()` route operations to the shared HFS+ helpers with the security prefix. `hfsplus_init_security()` calls `security_inode_init_security()` with `hfsplus_initxattrs()` as the callback for storing returned labels.

## Control Flow
Regular get/set calls receive a suffix from the VFS handler and prepend `security.` through `hfsplus_getxattr()` or `hfsplus_setxattr()`. During inode creation, the LSM returns an array of xattrs. The callback skips empty names, constructs full `security.<name>` strings, and stores each attribute through `__hfsplus_setxattr()`.

## Dependencies
The file depends on Linux security hooks, xattr namespace constants, HFS+ xattr helpers, NLS maximum string sizing, and kernel allocation APIs. It also depends on HFS+ support for creating the attributes tree when the first security xattr is stored.

## Integration Points
`hfsplus_init_security()` is called by HFS+ inode creation paths outside this file. The handler is included in `hfsplus_xattr_handlers[]` from `xattr.c`, making it visible to generic VFS xattr operations.

## Risks
Security initialization allocates a maximum-sized HFS+ xattr-name buffer and uses string copies, so caller-provided label names must fit within the assumed limit. Partial initialization can leave earlier labels stored if a later label fails. Empty LSM names are skipped, matching the callback's explicit guard.

## Test and Build Signals
Build coverage requires `CONFIG_SECURITY` interfaces and HFS+ xattr support. Runtime signals include creating files under an active LSM and observing security labels, direct get/set of `security.*` attributes, and correct error propagation for allocation failure or backend xattr storage failure.
