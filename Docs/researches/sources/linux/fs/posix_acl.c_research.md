# Research: sources/linux/fs/posix_acl.c

## Purpose
`posix_acl.c` provides generic VFS helpers for POSIX ACL caching, validation, permission checks, mode-bit equivalence, create/chmod ACL masking, xattr conversion, and high-level get/set/remove ACL operations. It lets filesystems reuse common ACL logic while delegating persistent storage to inode operations.

## Important APIs/Data Structures
Important APIs include `get_cached_acl()`, `get_cached_acl_rcu()`, `set_cached_acl()`, `forget_cached_acl()`, `forget_all_cached_acls()`, `get_inode_acl()`, `posix_acl_alloc()`, `posix_acl_clone()`, `posix_acl_valid()`, `posix_acl_equiv_mode()`, `posix_acl_from_mode()`, `posix_acl_permission()`, `__posix_acl_create()`, `__posix_acl_chmod()`, `posix_acl_chmod()`, `posix_acl_create()`, `posix_acl_update_mode()`, `posix_acl_from_xattr()`, `posix_acl_to_xattr()`, `set_posix_acl()`, `simple_set_acl()`, `simple_acl_create()`, `vfs_set_acl()`, `vfs_get_acl()`, `vfs_remove_acl()`, `do_set_acl()`, and `do_get_acl()`. Key structures are `struct posix_acl`, `struct posix_acl_entry`, and the xattr UAPI structures.

## Control Flow
ACL lookup first checks inode caches via `acl_by_type()` and RCU/refcount-safe cache helpers. On a miss, `__get_acl()` installs a task-specific uncached sentinel, calls either `i_op->get_acl()` or `i_op->get_inode_acl()`, then caches the result if the sentinel still matches. ACL creation obtains the parent's default ACL, clones it, masks it through the requested mode, and returns access/default ACLs to the caller. Setting an ACL through `vfs_set_acl()` translates idmapped-mount IDs, locks the inode, checks write-xattr permission and LSM hooks, breaks delegations if needed, and calls the filesystem `set_acl` path. Getting and removing ACLs follow similar VFS/LSM/type checks.

## Dependencies
The implementation depends on inode ACL fields (`i_acl`, `i_default_acl`), inode operation hooks (`get_acl`, `get_inode_acl`, `set_acl`), user namespace and mount idmapping helpers, xattr infrastructure, VFS inode locking, fsnotify, file delegations, LSM hooks, and POSIX ACL constants from `linux/posix_acl*.h`.

## Integration Points
Filesystems integrate by setting `IS_POSIXACL` support and implementing ACL inode operations. VFS xattr paths use `do_set_acl()` and `do_get_acl()` to convert between userspace xattr buffers and kernel ACLs. Simple in-memory filesystems can use `simple_set_acl()` and `simple_acl_create()`. Permission checks can use `posix_acl_permission()` with idmapped mount awareness.

## Risks
Cache races are a primary risk: sentinel handling must avoid permanently blocking cache updates and must release ACL references correctly. ID mapping is another sensitive area because filesystem ids, mount ids, and caller user namespace ids are intentionally translated at different boundaries. ACL validity ordering is strict, and incorrect masking can make mode bits and ACLs diverge. VFS set/remove paths must preserve delegation retry semantics and LSM notification ordering.

## Test/Build Signals
Build coverage requires POSIX ACL and xattr-capable filesystem configurations. Runtime signals include ACL permission checks for owner/user/group/mask/other entries, default ACL inheritance on create, chmod ACL updates, getfacl/setfacl xattr round trips, idmapped mount ACL behavior, symlink/default ACL rejection rules, LSM denial paths, and delegation retry behavior on network filesystems.
