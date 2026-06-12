# Research: sources/linux/fs/overlayfs/overlayfs.h

## Purpose
`overlayfs.h` is the central private interface for overlayfs. It defines shared constants, on-disk xattr/file-handle formats, mount mode enums, helper wrappers around VFS operations, inline feature predicates, and prototypes connecting lookup, directory iteration, inode, copy-up, export, superblock, xattr, and utility code.

## Important APIs/Data Structures
Important data structures include `struct ovl_fb`, `struct ovl_fh`, `struct ovl_metacopy`, `struct ovl_inode_params`, and `struct ovl_cattr`. The header defines enums for path type bits, xattr ids, inode flags, dentry flags, redirect modes, UUID modes, xino modes, verity modes, and fsync modes. Important helpers include `OVL_FS()`, `OVL_I()`, `ovl_xattr()`, `ovl_upper_mnt()`, `ovl_upper_mnt_idmap()`, `ovl_do_*()` VFS wrappers, feature predicates such as `ovl_redirect_follow()`, `ovl_origin_uuid()`, `ovl_should_sync()`, and declarations for the overlayfs subsystem APIs.

## Control Flow
This header does not implement one runtime flow; it defines the contracts other files follow. Upper-layer mutations go through `ovl_do_create()`, `ovl_do_unlink()`, `ovl_do_rename()`, xattr wrappers, and other idmapped VFS helpers. Lookup, copy-up, readdir, and superblock code share inline decisions about redirect, xino, UUID, volatile sync, same-fs inode numbering, and copy-up write triggers.

## Dependencies
The header depends on kernel VFS, uuid, fs-verity, namei, POSIX ACL, xattr, idmapped mount, and `ovl_entry.h` definitions. It assumes implementation files provide the declared symbols and that on-disk xattr formats remain consistent with copy-up, lookup, export, and users of persistent origins.

## Integration Points
Every listed overlayfs C file includes this header. `params.c` fills `struct ovl_config`; `super.c` owns `struct ovl_fs`; `namei.c` consumes file-handle and metacopy formats; `readdir.c` relies on path/type helpers; `util.c` implements much of the declared shared API; `xattrs.c` uses the xattr namespace definitions.

## Risks
Changing enum values or xattr/file-handle struct layouts is an on-disk compatibility risk. Inline helper semantics can affect every overlayfs code path. Idmapped wrapper mistakes can corrupt ownership or permission behavior on upper layers. Feature predicates must stay aligned with parameter validation; otherwise disallowed combinations like redirect/metacopy/userxattr/NFS export can leak into runtime.

## Test/Build Signals
Successful builds should compile all overlayfs objects with configurations toggling Unicode, POSIX ACL, fs-verity, NFS export, and debug options. Runtime signals include correct mount option behavior, copy-up ownership on idmapped mounts, stable file-handle origin decode, and no private xattr namespace exposure.
