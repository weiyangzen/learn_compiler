# Research: sources/linux/fs/xfs/xfs_acl.c

## Purpose
`xfs_acl.c` implements POSIX ACL get/set support for XFS by translating between Linux `struct posix_acl` objects and XFS ACL extended attributes stored in the root attribute namespace.

## Important APIs/Data Structures
- `xfs_acl_from_disk` validates and converts on-disk `struct xfs_acl` entries into `struct posix_acl`.
- `xfs_acl_to_disk` serializes a POSIX ACL into XFS's big-endian on-disk format.
- `xfs_get_acl` retrieves `SGI_ACL_FILE` or `SGI_ACL_DEFAULT` xattrs through `xfs_attr_get`.
- `__xfs_set_acl` upserts or removes the ACL xattr and updates the VFS ACL cache.
- `xfs_set_acl` performs public ACL validation, mode update calculation, ACL storage, and possible inode mode transaction.
- `xfs_forget_acl` invalidates cached ACLs when raw xattr paths bypass the ACL interface.

## Control Flow
Reads reject RCU mode, select the xattr name from the ACL type, allocate a value buffer through the attr layer, and convert valid data to a POSIX ACL; missing attributes become negative cache entries. Writes validate entry count and default-ACL directory rules, serialize ACL data for upsert or remove the attribute, and cache the result. For access ACLs, `xfs_set_acl` calls `posix_acl_update_mode` first, applies the xattr change, and only then updates inode mode in `xfs_acl_set_mode` to avoid mode changes when xattr update fails.

## Dependencies
The file depends on XFS inode/mount/transaction/attribute infrastructure, ACL disk format definitions, Linux POSIX ACL helpers, user namespace uid/gid conversion, XFS corruption reporting, and xattr names from `xfs_xattr.h`.

## Integration Points
The VFS inode operations use `xfs_get_acl` and `xfs_set_acl`. The XFS xattr code calls `xfs_forget_acl` when ACL xattrs are modified directly. The attr subsystem provides the actual root-namespace xattr storage.

## Risks
Disk ACL conversion must reject malformed counts, sizes, and tags to prevent corrupt metadata from entering the VFS ACL cache. Mode changes are transactionally separate from the xattr update, so failures after the xattr change can leave the ACL updated while the mode update fails. Raw xattr writers are responsible for providing valid ACL data and consistent inode mode.

## Test/Build Signals
Tests should cover access/default ACL get/set/remove, non-directory default ACL rejection, oversized ACLs, malformed on-disk ACL recovery paths, direct xattr modification invalidating caches, and ENOSPC during xattr update preserving the prior mode. Build coverage requires `CONFIG_XFS_POSIX_ACL`.
