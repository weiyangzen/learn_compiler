# Research: sources/linux/fs/btrfs/acl.c

## Purpose
This file implements Btrfs POSIX ACL get/set operations by storing ACLs in extended attributes. It bridges VFS POSIX ACL callbacks to Btrfs xattr read/write functions and keeps the inode ACL cache synchronized.

## Important APIs/Data Structures
- `btrfs_get_acl()` reads access or default ACL xattrs and converts them to `struct posix_acl`.
- `__btrfs_set_acl()` writes or removes ACL xattrs, optionally inside an existing Btrfs transaction.
- `btrfs_set_acl()` is the VFS-facing setter that updates inode mode for access ACLs and rolls it back on failure.
- ACL xattr names are `XATTR_NAME_POSIX_ACL_ACCESS` and `XATTR_NAME_POSIX_ACL_DEFAULT`.
- `AUTO_KFREE(value)` is used for temporary xattr buffers.

## Control Flow
`btrfs_get_acl()` rejects RCU lookup with `-ECHILD`, maps ACL type to an xattr name, probes xattr size with `btrfs_getxattr()`, allocates a buffer if needed, reads the value, and converts it with `posix_acl_from_xattr()`. Missing or zero-length ACLs return `NULL`; other errors become `ERR_PTR()`.

`__btrfs_set_acl()` validates ACL type, rejects default ACLs on non-directories unless clearing, converts non-null ACLs to xattr bytes in a `memalloc_nofs` section, writes through either `btrfs_setxattr()` with the provided transaction or `btrfs_setxattr_trans()`, and updates the cached ACL on success.

`btrfs_set_acl()` updates inode mode through `posix_acl_update_mode()` for access ACLs, calls `__btrfs_set_acl()`, and restores the old mode if the xattr write fails.

## Dependencies
The file depends on Linux POSIX ACL and xattr APIs, Btrfs xattr functions, Btrfs transaction handles, inode/dentry VFS types, scheduler/memory NOFS helpers, and `init_user_ns` for ACL xattr conversion.

## Integration Points
The declarations are controlled by `CONFIG_BTRFS_FS_POSIX_ACL` in `acl.h`, and `acl.o` is included by the Btrfs Makefile only under that config. The functions are intended to be installed in inode operations elsewhere in Btrfs.

## Risks
- ACL writes can happen while holding a transaction; the NOFS allocation scope prevents reclaim recursion deadlocks.
- Access ACL updates mutate `inode->i_mode`; rollback is required if persistent xattr update fails.
- Default ACLs on non-directories must be rejected or ignored when clearing.
- Using `init_user_ns` for conversion means idmapping semantics are handled before this conversion path.

## Test/Build Signals
Signals include ACL-enabled and ACL-disabled builds, setting/getting/removing access and default ACLs on files and directories, mode update/rollback tests, missing ACL returning `NULL`, RCU ACL lookup returning `-ECHILD`, and xattr failure injection.
