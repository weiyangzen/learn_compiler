# Research: sources/linux/fs/jfs/jfs_acl.h

## Purpose
This header provides the JFS POSIX ACL interface to other JFS code while hiding implementation details behind `CONFIG_JFS_POSIX_ACL`.

## Important APIs/Data Structures
When ACL support is enabled, it declares `jfs_get_acl`, `jfs_set_acl`, and `jfs_init_acl`. When ACL support is disabled, it provides an inline `jfs_init_acl` stub that returns success.

## Control Flow
There is no runtime control flow in the enabled case. In disabled builds, callers of `jfs_init_acl` compile to a no-op success path, avoiding conditional code at call sites for inode creation.

## Dependencies
The declarations depend on kernel `struct inode`, `struct dentry`, `struct posix_acl`, `struct mnt_idmap`, and JFS transaction id type `tid_t` being visible through includers. The header assumes `CONFIG_JFS_POSIX_ACL` matches Makefile inclusion of `acl.o`.

## Integration Points
`file.c` uses this header to conditionally install ACL inode operations. Inode creation paths can call `jfs_init_acl` without their own config guards. `acl.c` provides the enabled implementation.

## Risks
Only `jfs_init_acl` has a disabled stub here; disabled builds must avoid referencing `jfs_get_acl` and `jfs_set_acl` outside conditional code. Mismatched config guards would cause unresolved symbols or missing operation callbacks.

## Test/Build Signals
Build both `CONFIG_JFS_POSIX_ACL=y` and disabled configurations. Enabled builds should link `acl.o` and expose file inode ACL operations; disabled builds should compile callers through the stub and omit ACL operation table entries.
