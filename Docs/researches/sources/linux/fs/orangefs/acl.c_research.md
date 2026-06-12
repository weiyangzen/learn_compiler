# Research: sources/linux/fs/orangefs/acl.c

## Purpose
This file implements OrangeFS POSIX ACL get and set operations by storing ACLs in OrangeFS extended attributes. It bridges VFS ACL hooks with OrangeFS xattr upcalls and synchronizes mode updates that result from ACL changes.

## Important APIs and Data Structures
The exported filesystem hooks are `orangefs_get_acl()`, `orangefs_set_acl()`, and helper `__orangefs_set_acl()`. It uses POSIX ACL xattr names `XATTR_NAME_POSIX_ACL_ACCESS` and `XATTR_NAME_POSIX_ACL_DEFAULT`, conversion helpers `posix_acl_from_xattr()` and `posix_acl_to_xattr()`, and OrangeFS xattr helpers `orangefs_inode_getxattr()` and `orangefs_inode_setxattr()`.

## Control Flow
ACL reads reject RCU lookup with `-ECHILD`, select the correct xattr key by ACL type, allocate a maximum-size value buffer, fetch the xattr from OrangeFS, convert positive results to `struct posix_acl`, and treat `-ENODATA` or `-ENOSYS` as no ACL. ACL writes convert an ACL to xattr bytes when present, write or remove the xattr through `orangefs_inode_setxattr()`, and update the inode ACL cache on success. `orangefs_set_acl()` additionally calls `posix_acl_update_mode()` for access ACLs and propagates any resulting mode change through `__orangefs_setattr_mode()`.

## Dependencies
The file depends on OrangeFS protocol constants, `orangefs-kernel.h` declarations, the buffer-map header through shared OrangeFS includes, Linux POSIX ACL xattr helpers, current namespace conversions, and xattr support in the OrangeFS utility/xattr implementation.

## Integration Points
The functions are installed in file and directory inode operation tables in `inode.c` and `namei.c`. They integrate ACL state with OrangeFS server metadata via xattrs and with VFS inode state via `set_cached_acl()` and mode-setting helpers.

## Risks
ACL reads allocate the maximum xattr value size to avoid a probe call, so memory pressure can fail ACL lookup. Treating `-ENOSYS` as no ACL hides ACL support absence but is intentional compatibility behavior. Access ACL updates can imply mode changes, so failures after xattr update but before mode propagation would leave metadata partially changed.

## Test and Build Signals
Build requires `FS_POSIX_ACL`, POSIX ACL xattr helpers, and OrangeFS xattr helpers. Runtime tests should cover getfacl/setfacl on files and directories, default ACL inheritance, mode changes caused by access ACLs, ACL removal, missing ACL xattrs, and behavior when server-side xattr support is unavailable.
