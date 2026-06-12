# Research: sources/linux/fs/ext4/acl.c

## Purpose
This file implements ext4 POSIX ACL serialization, deserialization, retrieval, setting, and new-inode ACL initialization. ACLs are stored as ext4 extended attributes and protected by ext4 journal transactions when modified.

## Important APIs and Data Structures
- `ext4_acl_from_disk()` converts an on-disk ext4 ACL blob into a `struct posix_acl`.
- `ext4_acl_to_disk()` serializes a `struct posix_acl` into ext4's ACL xattr format.
- `ext4_get_acl()` reads access or default ACL xattrs and decodes them.
- `__ext4_set_acl()` writes access or default ACL xattrs through `ext4_xattr_set_handle()`.
- `ext4_set_acl()` is the VFS setter that initializes quotas, computes xattr journal credits, starts/stops a journal transaction, updates mode bits for access ACLs, and retries ENOSPC when appropriate.
- `ext4_init_acl()` derives ACLs from a parent directory for a newly created inode.

## Control Flow
ACL reads choose the xattr index from `ACL_TYPE_ACCESS` or `ACL_TYPE_DEFAULT`, query xattr size, allocate a buffer, fetch the xattr value, and convert it into in-memory ACL entries. ACL writes compute the xattr value, set it under an existing journal handle or a new transaction, and update cached ACL state. For access ACL changes, `ext4_set_acl()` may adjust `inode->i_mode` through `posix_acl_update_mode()` and mark the inode dirty in the same transaction.

## Dependencies
The file depends on POSIX ACL APIs, ext4 xattr APIs, quota initialization, ext4 journaling helpers from `ext4_jbd2.h`, and inode dirtying. It uses ACL layout definitions from `acl.h` and xattr namespace constants from `xattr.h`.

## Integration Points
When `CONFIG_EXT4_FS_POSIX_ACL` is enabled, `acl.h` exposes `ext4_get_acl`, `ext4_set_acl`, and `ext4_init_acl` to inode and creation paths. ACL values are stored through the same xattr layer used by other ext4 namespaces, so journal credit calculation and xattr block updates are shared.

## Risks
Serialization must validate sizes exactly to avoid accepting truncated, overlong, or malformed ACL blobs. ACL writes combine permission-mode changes and xattr updates; failing to keep them in one journal transaction could leave inconsistent metadata. Default ACLs are only valid on directories, and this file enforces that with `-EACCES`.

## Test and Build Signals
Build with `CONFIG_EXT4_FS_POSIX_ACL`. Runtime tests include `getfacl`/`setfacl` for access and default ACLs, ACL inheritance on new files and directories, mode-bit updates after ACL changes, ENOSPC retry behavior for ACL xattrs, and fsck-clean images after journal replay.
