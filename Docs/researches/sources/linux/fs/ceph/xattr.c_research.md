# Research: sources/linux/fs/ceph/xattr.c

## Purpose
This file implements CephFS xattr handling. It supports real xattrs cached in an inode-local rb-tree, Ceph virtual xattrs backed by inode/client state, synchronous MDS xattr updates when local cap-backed updates are not possible, xattr listing, VFS xattr handlers, and ACL/security context setup helpers.

## Important APIs/Data Structures
- `struct ceph_vxattr` describes a virtual xattr name, getter, existence predicate, and flags.
- `ceph_dir_vxattrs`, `ceph_file_vxattrs`, and `ceph_common_vxattrs` define supported virtual attributes.
- `struct ceph_inode_xattr` and `struct ceph_inode_xattrs_info` from `super.h` back cached real xattrs.
- `__ceph_getxattr()`, `ceph_listxattr()`, and `__ceph_setxattr()` implement the core get/list/set paths.
- `__ceph_build_xattrs_blob()` re-encodes dirty rb-tree xattrs into a Ceph buffer for cap flushes.
- `ceph_security_init_secctx()` and `ceph_release_acl_sec_ctx()` manage security/ACL/fscrypt setup context.
- `ceph_xattr_handlers[]` registers the VFS xattr handler.

## Control Flow
Gets first distinguish `ceph.*` names. Recognized virtual xattrs refresh the needed stat/cap data, call the callback, and enforce `-ERANGE` when a supplied buffer is too small. Unrecognized `ceph.*` names are sent to the MDS as getvxattr. Other namespaces use the cached xattr blob: if xattr caps or versions are missing, the code requests xattrs from the MDS, builds the rb-tree from the encoded blob, then looks up the requested name.

Sets reject snapped inodes, handle readonly virtual xattrs, and pass unhandled `ceph.*` names directly to the MDS. For normal namespaces, the code preallocates name/value/node/cap-flush resources, checks for exclusive xattr caps and max xattr blob size, optionally takes `snap_rwsem` to protect snapshot ordering, updates the rb-tree, marks xattr caps dirty, and updates ctime. If local update is not valid or too large, it falls back to `ceph_sync_setxattr()` with an MDS request.

Listing builds the xattr index if needed and copies null-terminated names. Destroy and build helpers maintain tree counts and encoded blob versions.

## Dependencies
The file depends on `super.h`, `mds_client.h`, libceph decode/pagelist/buffer helpers, Linux xattr/security/POSIX ACL APIs, Ceph cap helpers, MDS request functions, OSD map access for pool names, and optional security label/fscrypt/ACL configs.

## Integration Points
`super.c` installs `ceph_xattr_handlers` on the superblock. Cap snapshot code in `snap.c` calls `__ceph_build_xattrs_blob()` to freeze dirty xattr state. Inode creation paths use ACL/security context helpers. MDS getattr/setxattr/getvxattr requests populate or update the cached blob and version.

## Risks
The cached blob and rb-tree are versioned and protected by `i_ceph_lock`; `__build_xattrs()` can drop and reacquire the lock, so callers must tolerate races and recompute sizes. Local setxattr depends on holding `CEPH_CAP_XATTR_EXCL`; otherwise it must sync with the MDS. Virtual xattr callbacks expose state that may require fresh stats. Security xattr access during trace filling can deadlock, so the code returns `-EBUSY` in those paths.

## Test/Build Signals
Coverage should include virtual layout/quota/stat/caps xattrs, non-virtual user/trusted/security xattrs, listxattr buffer sizing, xattr create/replace/remove flags, fallback to synchronous MDS set, max xattr size rejection, dirty xattr blob rebuild, cap-snapshot xattr preservation, security label initialization, and builds with/without security labels, POSIX ACLs, and fscrypt.
