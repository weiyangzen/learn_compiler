# Research: sources/linux/fs/ntfs3/xattr.c

## Purpose
`xattr.c` implements NTFS3 extended attributes, POSIX ACL storage on top of NTFS EAs, NTFS-specific system xattrs, and WSL permission metadata. It exposes the driver's xattr handler table to VFS.

## Important APIs/Data Structures
- EA helpers compute packed/unpacked `struct EA_FULL` sizes and locate named EAs.
- `ntfs_read_ea()` reads and validates the complete `ATTR_EA_INFO` and `ATTR_EA` payload.
- `ntfs_list_ea()`, `ntfs_get_ea()`, and `ntfs_set_ea()` implement generic EA listing, reading, creation, replacement, removal, resizing, and resident/nonresident writes.
- ACL support under `CONFIG_NTFS3_FS_POSIX_ACL` includes `ntfs_get_acl()`, `ntfs_set_acl()`, and `ntfs_init_acl()`.
- `ntfs_acl_chmod()` updates ACL state after mode changes.
- `ntfs_getxattr()` and `ntfs_setxattr()` dispatch `system.dos_attrib`, `system.ntfs_attrib`, `system.ntfs_attrib_be`, `system.ntfs_security`, and arbitrary NTFS EAs.
- `ntfs_save_wsl_perm()` and `ntfs_get_wsl_perm()` persist `$LXUID`, `$LXGID`, `$LXMOD`, and `$LXDEV`.
- `ntfs_xattr_handlers[]` exports the VFS xattr handler.

## Control Flow
EA reads first locate `ATTR_EA_INFO` and `ATTR_EA`, validate size limits from `$AttrDef`, read resident or nonresident EA data, and then validate each EA record. Setting an EA loads existing records with spare space, removes any previous matching name, appends a new record if needed, updates `EA_INFO`, resizes `ATTR_EA`, writes resident or nonresident data, updates inode flags, parent-update flags, ctime, and dirty state. ACL functions translate POSIX ACLs to/from EA xattr values and cache successful lookups.

## Dependencies
The file uses kernel `posix_acl`, `posix_acl_xattr`, and xattr APIs, plus local NTFS structures and helpers. It calls internal functions for attribute lookup/insertion/removal/resizing, run loading, security descriptor lookup/insertion, WSL permission persistence, inode dirtying, and forced-shutdown checks.

## Integration Points
- `super.c` attaches `ntfs_xattr_handlers` to `sb->s_xattr`.
- Inode creation and chmod paths call `ntfs_init_acl()` and `ntfs_acl_chmod()`.
- Inode read/write paths use WSL permission helpers to bridge NTFS EAs to Linux uid/gid/mode/dev.
- Security descriptor xattrs integrate with `$Secure` through `ntfs_get_security_by_id()` and `ntfs_insert_security()`.
- EA size limits come from the `$AttrDef` table loaded during mount.

## Risks
- EA parsing handles untrusted variable-length records; malformed `size`, `name_len`, or `elength` fields can corrupt iteration if validation is incomplete.
- `ntfs_set_ea()` touches multiple attributes and may create/remove both `ATTR_EA_INFO` and `ATTR_EA`; partial failures can leave metadata dirty.
- Some getxattr size errors return `-ENODATA` where VFS callers might expect `-ERANGE`, so compatibility should be watched.
- WSL permission updates are multi-EA operations and the comment notes no rollback on partial failure.
- ACL mode updates must keep Linux inode mode, cached ACLs, and NTFS EA data consistent.
- Security descriptor replacement depends on validating self-relative descriptors and updating the standard information attribute.

## Test/Build Signals
- Build with and without `CONFIG_NTFS3_FS_POSIX_ACL`.
- Tests should cover listing, reading, creating, replacing, deleting EAs, resident-to-nonresident EA growth, maximum EA sizes, and malformed EA records.
- ACL tests should cover access/default ACLs, non-directory default ACL rejection, symlink rejection, chmod propagation, and cache behavior.
- WSL metadata tests should verify uid/gid/mode/dev round trips and partial-failure behavior.
