# Research: sources/linux/fs/ext4/xattr_security.c

## Purpose

This file implements ext4's `security.*` xattr namespace handler and the inode-creation hook that initializes Linux Security Module labels in ext4 xattrs.

## Important APIs/Data Structures

- `ext4_xattr_security_handler` is the exported VFS xattr handler for `XATTR_SECURITY_PREFIX`.
- `ext4_xattr_security_get` and `ext4_xattr_security_set` call the core ext4 xattr get/set paths with `EXT4_XATTR_INDEX_SECURITY`.
- `ext4_init_security` invokes `security_inode_init_security`.
- `ext4_initxattrs` is the callback that stores each LSM-provided `struct xattr` using `ext4_xattr_set_handle` and `XATTR_CREATE`.

## Control Flow

Normal VFS get/set operations go directly through the namespace handler into the core xattr engine. During inode initialization, `ext4_init_security` asks the LSM layer for initial security xattrs. For each returned xattr, `ext4_initxattrs` writes it under the security namespace using the caller-provided ext4 journal handle.

## Dependencies

The file depends on Linux security hooks, xattr structures, ext4 journaling handles, and the core ext4 xattr implementation. It is conditionally wired by `CONFIG_EXT4_FS_SECURITY` in the header and handler map.

## Integration Points

- Called from ext4 inode creation paths that need initial LSM labels.
- Registered in `ext4_xattr_handlers` and `ext4_xattr_handler_map` when security support is configured.
- Uses `ext4_xattr_set_handle` so label creation participates in the same transaction as inode creation.

## Risks

- Failure to initialize security xattrs can fail inode creation or leave security policy labels absent, depending on LSM behavior.
- The callback loops until `xattr->name == NULL`; malformed arrays from callers would be dangerous, though the LSM API owns that contract.
- Security namespace availability depends on build configuration, so tests must cover both configured and unconfigured paths.

## Test/Build Signals

- Compile with `CONFIG_EXT4_FS_SECURITY=y`.
- Runtime signals include SELinux/AppArmor/Smack label creation on new files, `getfattr -n security.*` behavior under appropriate privileges, and error-path testing when xattr creation fails.
