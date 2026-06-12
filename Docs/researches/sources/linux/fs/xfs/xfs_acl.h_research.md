# Research: sources/linux/fs/xfs/xfs_acl.h

## Purpose
`xfs_acl.h` declares the XFS POSIX ACL hooks and provides no-op or `NULL` stubs when ACL support is disabled.

## Important APIs/Data Structures
- `xfs_get_acl`, `xfs_set_acl`, `__xfs_set_acl`, and `xfs_forget_acl` are declared under `CONFIG_XFS_POSIX_ACL`.
- Disabled builds define `xfs_get_acl` and `xfs_set_acl` as `NULL`, make `__xfs_set_acl` return success, and make `xfs_forget_acl` a no-op.

## Control Flow
The header performs compile-time selection of ACL behavior. Runtime conversion and xattr changes are in `xfs_acl.c`.

## Dependencies
It depends on Linux `struct inode`, `struct dentry`, `struct mnt_idmap`, `struct posix_acl`, and the `CONFIG_XFS_POSIX_ACL` option.

## Integration Points
XFS inode operation tables and xattr mutation paths include this header to wire POSIX ACL behavior without duplicating configuration checks.

## Risks
The disabled `__xfs_set_acl` stub returning zero means callers must rely on higher-level operation tables being `NULL` to prevent user-visible ACL operations. Signature drift between stubs and real declarations would break one build configuration.

## Test/Build Signals
Compile XFS with ACL support enabled and disabled. Disabled-build tests should verify ACL syscalls are not advertised while internal callers using `__xfs_set_acl` still compile.
