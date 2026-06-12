# Research: sources/linux/fs/ceph/acl.c

## Purpose
`acl.c` implements POSIX ACL support for the Ceph filesystem client. It retrieves ACL xattrs from Ceph, updates access/default ACLs, adjusts inode mode when access ACLs require it, prepares ACL xattrs during inode creation, and seeds inode ACL caches.

## Important APIs and Data Structures
Public functions are `ceph_get_acl()`, `ceph_set_acl()`, `ceph_pre_init_acls()`, and `ceph_init_inode_acls()`. The helper `ceph_set_cached_acl()` caches ACLs only when the inode has `CEPH_CAP_XATTR_SHARED`; otherwise it forgets cached ACLs.

Important data structures include `struct posix_acl`, `struct ceph_inode_info`, `struct ceph_acl_sec_ctx`, `struct ceph_pagelist`, and VFS inode/dentry/idmap state.

## Control Flow
`ceph_get_acl()` rejects RCU lookup with `-ECHILD`, maps ACL type to the correct POSIX ACL xattr name, gets xattr size with `__ceph_getxattr()`, allocates a buffer, retries `-ERANGE` up to ten times, converts xattr bytes with `posix_acl_from_xattr()`, and updates the ACL cache on success.

`ceph_set_acl()` rejects snapshot inodes as read-only, validates ACL type, updates mode for access ACLs with `posix_acl_update_mode()`, serializes the ACL with `posix_acl_to_xattr()`, applies mode/ctime changes through `__ceph_setattr()` if needed, then writes or removes the ACL xattr with `__ceph_setxattr()`. If xattr update fails after mode change, it attempts to restore old mode and ctime.

`ceph_pre_init_acls()` computes inherited ACLs for new inode creation, drops equivalent access ACLs, encodes one or two ACL xattrs into a Ceph pagelist, and stores the result in `ceph_acl_sec_ctx`. `ceph_init_inode_acls()` installs cached ACLs from that context.

## Dependencies
The file depends on Ceph inode/client helpers, Ceph MDS xattr and setattr operations, POSIX ACL conversion helpers, Ceph pagelist encoding, and capability state protected by `i_ceph_lock`.

## Integration Points
This file is compiled when `CONFIG_CEPH_FS_POSIX_ACL` is enabled. It integrates with VFS ACL inode operations, Ceph xattr transport to the MDS, inode creation security context handling, and Ceph capability caching rules.

## Risks
ACL cache validity depends on `CEPH_CAP_XATTR_SHARED`; caching without that cap would risk stale permissions. `ceph_set_acl()` has a two-step mode then xattr update, so rollback can fail silently. `ceph_get_acl()` maps most unexpected getxattr failures to `-EIO`, which preserves VFS semantics but hides exact server errors.

## Test and Build Signals
Signals include successful build with `CONFIG_CEPH_FS_POSIX_ACL`, passing POSIX ACL tests on Ceph mounts, correct inherited default ACLs on mkdir/create, access ACL mode synchronization, snapshot ACL writes returning `-EROFS`, and stable ACL caching across capability changes.
