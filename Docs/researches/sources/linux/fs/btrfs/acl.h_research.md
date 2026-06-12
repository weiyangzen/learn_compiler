# Research: sources/linux/fs/btrfs/acl.h

## Purpose
This header declares Btrfs POSIX ACL entry points and provides stubs when ACL support is disabled. It allows the rest of Btrfs to reference ACL operations while keeping object inclusion controlled by Kconfig.

## Important APIs/Data Structures
- Enabled declarations: `btrfs_get_acl()`, `btrfs_set_acl()`, and `__btrfs_set_acl()`.
- Forward declarations cover `struct posix_acl`, `struct inode`, `struct btrfs_trans_handle`, `struct mnt_idmap`, and `struct dentry`.
- Disabled stubs define `btrfs_get_acl` and `btrfs_set_acl` as `NULL`, and inline `__btrfs_set_acl()` returns `-EOPNOTSUPP`.

## Control Flow
The header has compile-time control flow around `CONFIG_BTRFS_FS_POSIX_ACL`. When enabled, callers link to implementations in `acl.c`. When disabled, inode operation tables can use `NULL` function pointers, and internal attempts to set ACLs through `__btrfs_set_acl()` fail consistently with operation-not-supported.

## Dependencies
The enabled path depends on VFS ACL and dentry/idmap types. The disabled path includes `<linux/errno.h>` for `-EOPNOTSUPP`. Both paths depend on Btrfs transaction type declarations.

## Integration Points
This header is tied to `sources/linux/fs/btrfs/Kconfig` option `BTRFS_FS_POSIX_ACL` and the Makefile rule that adds `acl.o` only when that option is set. It is the interface consumed by Btrfs inode/xattr code that needs optional ACL support.

## Risks
- Function-pointer stubs must match VFS expectations when ACL support is off.
- Internal callers of `__btrfs_set_acl()` must handle `-EOPNOTSUPP` in disabled builds.
- Forward declarations must stay in sync with implementation signatures as VFS APIs evolve.

## Test/Build Signals
Signals include successful builds with `CONFIG_BTRFS_FS_POSIX_ACL=y` and `n`, no unresolved `btrfs_*_acl` symbols in disabled builds, and runtime behavior showing ACL operations are unsupported when the config is off.
