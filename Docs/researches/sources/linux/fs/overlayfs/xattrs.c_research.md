# Research: sources/linux/fs/overlayfs/xattrs.c

## Purpose
`xattrs.c` implements overlayfs user-visible extended attribute handling. It filters private overlay xattrs, escapes overlay-owned xattr names when users access the overlay namespace, copies up lower objects before mutation, and selects trusted or user overlay xattr handlers based on mount configuration.

## Important APIs/Data Structures
Important APIs include `ovl_is_private_xattr()`, `ovl_listxattr()`, and `ovl_xattr_handlers()`. Internal callbacks are `ovl_xattr_get()`, `ovl_xattr_set()`, `ovl_own_xattr_get()`, `ovl_own_xattr_set()`, `ovl_other_xattr_get()`, and `ovl_other_xattr_set()`. Handler arrays distinguish trusted overlay xattrs from user overlay xattrs and include a catch-all handler for other namespaces.

## Control Flow
Reads choose the current real path through `ovl_i_path_real()` and call `vfs_getxattr()` under overlay credentials. Sets/removes copy up the dentry if it lacks an upper object, acquire upper write access, mutate the real upper xattr, drop write access, and copy timestamps/attributes back to the overlay inode. Listing calls `vfs_listxattr()` on the real dentry, removes private overlay xattrs, and unescapes escaped overlay names for user-visible output.

## Dependencies
The file depends on Linux xattr APIs, overlayfs xattr prefix constants, copy-up, write access wrappers, credential override, real-path helpers, and inode attribute copying. It uses `simple` string prefix filtering but relies on the namespace constants in `overlayfs.h`.

## Integration Points
`super.c` installs `sb->s_xattr = ovl_xattr_handlers(ofs)`. `inode.c` calls `ovl_is_private_xattr()` for permission/filter decisions. Copy-up and util code use private xattrs such as origin, opaque, redirect, metacopy, uuid, impure, protattr, upper, and whiteout; this file prevents those from leaking unless accessed through escaped user-visible names.

## Risks
Private xattr filtering is security- and integrity-sensitive: exposing or allowing direct mutation of overlay metadata could corrupt lookup, copy-up, whiteout, or index semantics. Copy-up on xattr removal first checks that the lower xattr exists, avoiding needless copy-up but requiring careful error propagation. Escaped-name length must respect `XATTR_NAME_MAX`.

## Test/Build Signals
Tests should cover list/get/set/remove for user, trusted, security, and overlay-prefixed xattrs; userxattr mounts; lower-only xattr reads; copy-up caused by xattr set/remove; escaped overlay xattr names; private xattr filtering; and permission differences for trusted xattrs.
