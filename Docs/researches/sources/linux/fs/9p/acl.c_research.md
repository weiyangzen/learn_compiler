# Research: sources/linux/fs/9p/acl.c

## Purpose
Implements POSIX ACL support for 9P, mapping Linux ACL operations to 9P extended attributes and inode ACL caches.

## Important APIs/data structures
Key APIs are `v9fs_get_acl`, `v9fs_iop_get_inode_acl`, `v9fs_iop_get_acl`, `v9fs_iop_set_acl`, `v9fs_acl_chmod`, `v9fs_set_create_acl`, `v9fs_acl_mode`, and `v9fs_put_acl`. It uses POSIX ACL xattr names, `struct posix_acl`, p9 fids, and session flags `V9FS_ACCESS_CLIENT`/`V9FS_POSIX_ACL`.

## Control flow
ACL get paths fetch xattrs through a fid, convert xattr bytes to `struct posix_acl`, and cache defaults/access ACLs on inode instantiation. Set paths validate ACLs, convert to xattr format, enforce client-access ownership/link restrictions, update mode when access ACLs collapse to mode bits, and write remote xattrs. Create/chmod helpers propagate inherited ACLs and synchronize mode-related ACL state.

## Dependencies
Depends on POSIX ACL core, xattr helpers from `xattr.c`, fid lookup from `fid.c`, session/protocol state from `v9fs.h`, and dotl setattr from VFS inode code.

## Integration points
Hooked into inode operations through function pointers declared in `acl.h`; used by inode creation, getattr/cache initialization, chmod, and xattr handlers.

## Risks
ACL behavior changes depending on access mode: non-client access allows direct server xattr operations, while client mode uses cached ACLs. Incorrect cache invalidation or mode updates could create permission mismatches. Symlinks and non-directories have special rejection rules.

## Test/build signals
Built only with `CONFIG_9P_FS_POSIX_ACL`. Signals include ACL xattr get/set tests, inherited ACLs on create, chmod ACL updates, and correct no-op behavior when ACL support is disabled via header stubs.
