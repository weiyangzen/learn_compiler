# Research: sources/linux/fs/fuse/acl.c

## Purpose
`acl.c` adapts POSIX ACL VFS operations to FUSE extended attribute requests. It retrieves, sets, removes, and invalidates ACLs while preserving compatibility with older FUSE daemons that did not advertise `FUSE_POSIX_ACL`.

## Important APIs and Data Structures
The public operations are `fuse_get_acl()`, `fuse_get_inode_acl()`, and `fuse_set_acl()`. The helper `__fuse_get_acl()` performs xattr retrieval and conversion to `struct posix_acl`. `fuse_no_acl()` centralizes the compatibility rule based on `fc->posix_acl` and the inode user namespace.

## Control Flow
ACL reads reject RCU mode with `-ECHILD`, reject bad inodes with `-EIO`, map ACL type to the POSIX ACL xattr name, allocate a page-sized buffer, call `fuse_getxattr()`, and convert positive-size results with `posix_acl_from_xattr()`. Empty, missing, or unsupported ACLs become `NULL` where allowed. Setting an ACL maps the type to an xattr name, converts an ACL to xattr bytes, validates page-size bounds, optionally requests `FUSE_SETXATTR_ACL_KILL_SGID`, and calls `fuse_setxattr()` or `fuse_removexattr()`. For POSIX-ACL-aware connections, cached ACLs and inode attributes are invalidated.

## Dependencies
The file depends on FUSE inode/connection helpers, POSIX ACL helpers, xattr names and conversion routines, idmapped mount checks, and FUSE xattr operations.

## Integration Points
VFS inode/dentry ACL operations call into these functions. FUSE daemon behavior is reached through `fuse_getxattr()`, `fuse_setxattr()`, and `fuse_removexattr()`. Attribute and ACL caches are coordinated with `forget_all_cached_acls()` and `fuse_invalidate_attr()`.

## Risks
Compatibility handling is subtle: daemons without `FUSE_POSIX_ACL` may still manage ACL xattrs themselves, but kernel permission checking must not be enabled for incompatible namespaces. Buffer size is limited to `PAGE_SIZE`, so large ACLs return `-E2BIG`. Setgid stripping depends on idmap and group capability checks.

## Test/Build Signals
Signals include POSIX ACL get/set/remove tests on FUSE mounts, behavior with and without `FUSE_POSIX_ACL`, idmapped mount ACL tests, and xattr error propagation for `ENODATA`, `EOPNOTSUPP`, and `ERANGE`.
