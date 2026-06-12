# Research: sources/linux/fs/jfs/acl.c

## Purpose
This file implements POSIX ACL get, set, and inode-initialization logic for JFS. ACLs are stored as extended attributes and coordinated with JFS transactions so permission metadata and ACL xattrs commit consistently.

## Important APIs/Data Structures
Exported functions are `jfs_get_acl`, `jfs_set_acl`, and `jfs_init_acl`. The code uses `struct posix_acl`, xattr names `XATTR_NAME_POSIX_ACL_ACCESS` and `XATTR_NAME_POSIX_ACL_DEFAULT`, transaction ids (`tid_t`), and the JFS inode `commit_mutex`. It converts ACL values with `posix_acl_from_xattr` and `posix_acl_to_xattr`.

## Control Flow
`jfs_get_acl` rejects RCU lookup with `-ECHILD`, maps the ACL type to an xattr name, fetches the xattr size, reads the value if present, and parses it into a `posix_acl`. `jfs_set_acl` starts a transaction, locks the inode commit mutex, updates mode bits for access ACLs through `posix_acl_update_mode`, writes the ACL xattr through `__jfs_set_acl`, optionally updates inode mode/ctime, commits, then ends the transaction. `jfs_init_acl` derives inherited ACLs for a new inode and writes default/access ACLs inside the caller-supplied transaction.

## Dependencies
The file depends on JFS xattr helpers `__jfs_getxattr` and `__jfs_setxattr`, transaction helpers `txBegin`, `txCommit`, and `txEnd`, POSIX ACL conversion/update APIs, and inode dirty/cached ACL APIs.

## Integration Points
`file.c` installs `jfs_get_acl` and `jfs_set_acl` in file inode operations when `CONFIG_JFS_POSIX_ACL` is enabled. Inode creation code outside this file calls `jfs_init_acl` to inherit directory ACLs. The header `jfs_acl.h` exposes these functions or stubs.

## Risks
Mode and ACL updates must remain transactionally aligned; a failure between xattr writing and inode mode update would be visible if not handled under one commit. `jfs_set_acl` uses `nop_mnt_idmap`, so idmapped mount semantics are intentionally not applied in this code. Allocation failures while converting ACLs return `-ENOMEM`, and malformed xattrs surface through POSIX ACL parsing.

## Test/Build Signals
Build coverage requires `CONFIG_JFS_POSIX_ACL`. Tests should cover RCU ACL lookup rejection, missing ACL xattr mapping to no ACL, inherited default ACL creation, chmod-induced ACL updates, xattr write failures, and transaction commit failure mapping.
