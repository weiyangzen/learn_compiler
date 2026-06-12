# Research: sources/linux/include/linux/posix_acl.h

## Purpose
Defines in-kernel POSIX ACL representation, reference management, VFS ACL APIs, and stubs for filesystems built without POSIX ACL support.

## Important APIs/data structures
`struct posix_acl_entry` stores tag, permissions, and uid/gid. `struct posix_acl` contains a grouped header with refcount, count, RCU head, and flexible entries. APIs include allocation/init, clone, mode conversion, create/chmod helpers, cache get/set/forget, validation, permission checks, VFS set/get/remove/listxattr, `posix_acl_dup()`, and `posix_acl_release()`.

## Control flow
Filesystems allocate or fetch ACLs, update mode bits during create/chmod, cache ACL pointers in inodes, and release references through refcounted RCU freeing.

## Dependencies
The header uses bug checks, slab allocation, RCU, refcount, UAPI ACL constants, inode/dentry/idmap types, and user namespace types.

## Integration points
VFS permission checks, inode ACL caches, filesystem xattrs, idmapped mounts, and simple filesystem helpers integrate through this header.

## Risks
The struct layout is guarded by `static_assert`; new members must stay inside the grouped header. Disabled `CONFIG_FS_POSIX_ACL` stubs often succeed with no ACLs but VFS xattr operations return `-EOPNOTSUPP`.

## Test/build signals
Build filesystems with and without `CONFIG_FS_POSIX_ACL`. Tests should cover ACL create/chmod, cache invalidation, RCU lookup, idmapped permissions, and xattr get/set/remove behavior.
