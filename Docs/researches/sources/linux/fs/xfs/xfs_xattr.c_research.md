# Research: sources/linux/fs/xfs/xfs_xattr.c

## Purpose
This file connects Linux VFS extended attribute operations to XFS attribute storage. It implements get/set/list handlers, namespace translation, optional logged xattr enablement for debug LARP support, reserved-block use for privileged namespaces, ACL cache invalidation, and listxattr formatting.

## Important APIs/data structures
Key entry points are `xfs_attr_change`, `xfs_vn_listxattr`, and the exported `xfs_xattr_handlers` array. Static helpers include `xfs_attr_grab_log_assist`, `xfs_attr_want_log_assist`, `xfs_xattr_get`, `xfs_xattr_set`, `xfs_xattr_flags_to_op`, `xfs_xattr_put_listent`, and `__xfs_xattr_put_listent`. The main data structure passed into libxfs is `struct xfs_da_args`.

## Control flow
Set/remove operations attach quotas, set permissive lookup flags for removals, optionally enable logged xattrs, fill owner/geometry/fork/hash fields, and call `xfs_attr_set` with reserve-block permission for root or secure namespaces. VFS get builds an args structure and calls `xfs_attr_get`. Listing initializes an attribute list context that filters private namespaces, maps SGI ACL names to POSIX ACL system names, gates trusted attributes on `CAP_SYS_ADMIN`, and writes prefixed NUL-terminated names or computes required size.

## Dependencies
The file depends on XFS attr code, da btree geometry, quota attachment, ACL helpers, log incompat feature support, VFS xattr handler interfaces, POSIX ACL xattr names, capability checks, and shutdown/zapped-fork checks.

## Integration points
VFS xattr operations reach XFS through `xfs_xattr_handlers` and `xfs_vn_listxattr`. Attribute mutations integrate with transaction/log machinery through `xfs_attr_set` and with quota accounting through `xfs_qm_dqattach`.

## Risks
Namespace translation must not leak private attributes or trusted names to unprivileged users. Logged xattr feature enabling changes on-disk log compatibility and is intentionally debug-gated. ENOSPC reserve usage must remain limited to namespaces needed for security/ACL correctness.

## Test/build signals
Test get/set/remove/list for user, trusted, security, and ACL names; insufficient list buffer `-ERANGE`; non-admin trusted listing; zapped attr fork `-EIO`; ENOSPC behavior for ACL/security attrs; and debug builds with `xfs_globals.larp`.
