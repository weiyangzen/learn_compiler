# Research: sources/linux/fs/smb/client/xattr.c

## Purpose
This file implements CIFS/SMB extended attribute handlers. It maps Linux VFS xattr operations to SMB server operations for user EAs, DOS attribute pseudo-xattrs, creation time pseudo-xattrs, and NT security descriptor/ACL xattrs with both legacy `cifs` and newer `smb3` names.

## Important APIs/Data Structures
- Xattr names include `system.cifs_acl`, `system.cifs_ntsd`, `system.cifs_ntsd_full`, `system.smb3_acl`, `system.smb3_ntsd_sacl`, `system.smb3_ntsd_owner`, `system.smb3_ntsd`, `system.smb3_ntsd_full`, `user.cifs.dosattrib`, `user.smb3.dosattrib`, `user.cifs.creationtime`, and `user.smb3.creationtime`.
- Handler flags distinguish `XATTR_USER`, `XATTR_CIFS_ACL`, `XATTR_CIFS_NTSD_SACL`, `XATTR_CIFS_NTSD_OWNER`, `XATTR_CIFS_NTSD`, and `XATTR_CIFS_NTSD_FULL`.
- `cifs_xattr_set()` and `cifs_xattr_get()` are the main VFS xattr callbacks.
- `cifs_listxattr()` lists server EAs through `query_all_EAs`.
- `cifs_xattr_handlers[]` registers user, OS/2, ACL, and NTSD handler variants.

## Control Flow
Set operations acquire a tlink, allocate a dentry path buffer, resolve the full path, enforce maximum EA size, then dispatch by handler flag. User pseudo-xattrs for DOS attributes and creation time call `set_file_info`; other user EAs call `server->ops->set_EA` unless xattrs are disabled. ACL and NTSD writes copy the user-provided security descriptor and call `server->ops->set_acl` with owner/group/DACL/SACL flags derived from the xattr name.

Get operations follow the same tlink/path setup. DOS attributes and creation time first revalidate inode attributes and return fixed-size values. User EAs call `query_all_EAs`. ACL and NTSD reads call `server->ops->get_acl` with `OWNER_SECINFO`, `GROUP_SECINFO`, `DACL_SECINFO`, and/or `SACL_SECINFO`, copy the descriptor if the caller supplied a buffer, and otherwise return the descriptor length.

## Dependencies
The file depends on Linux VFS xattr interfaces, inode/dentry types, POSIX ACL xattr declarations, and SMB client internals from `cifsfs.h`, `cifsglob.h`, `cifsproto.h`, `cifs_debug.h`, `cifs_fs_sb.h`, `cifs_unicode.h`, and `cifs_ioctl.h`. It relies heavily on per-server operation callbacks in `pTcon->ses->server->ops`.

## Integration Points
This is the VFS-facing integration layer for SMB xattrs. It connects Linux `getxattr`, `setxattr`, and `listxattr` calls to SMB protocol operations, updates cached inode attributes on successful pseudo-xattr changes, and exposes security descriptors through stable system xattr names.

## Risks
- ACL/NTSD full descriptor requests can include SACL data, which may require special server permissions and can fail differently from DACL-only requests.
- User EA handling is disabled by `CIFS_MOUNT_NO_XATTR`; pseudo-xattrs for DOS attributes and creation time bypass normal EA storage and mutate file basic info.
- Size handling for ACL reads assigns `-ERANGE` into an unsigned `u32 acllen` before assigning to signed `rc`, which is worth careful review in callers and compilers.
- Every path-based operation depends on `build_path_from_dentry()` and tlink lifetime management; leaks or stale paths would affect VFS xattr correctness.

## Test/Build Signals
Build signals include successful registration of `cifs_xattr_handlers[]` and resolution of server op callbacks. Runtime signals should cover `getfattr`/`setfattr` for user EAs, `user.cifs.dosattrib` and `user.smb3.dosattrib`, creation time pseudo-xattrs, ACL/NTSD reads and writes, `listxattr`, `CIFS_MOUNT_NO_XATTR`, too-small buffers returning `-ERANGE`, and servers lacking EA or ACL callbacks returning `-EOPNOTSUPP`.
