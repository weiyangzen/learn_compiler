# Research: sources/linux/security/inode.c

## Purpose
This file implements `securityfs`, the lightweight pseudo filesystem mounted at `/sys/kernel/security`. It provides the kernel-side creation/removal API used by security and integrity subsystems to expose control and status files, and optionally publishes an `lsm` file listing active LSM names.

## Important APIs/data structures
- `securityfs_create_file()`, `securityfs_create_dir()`, and `securityfs_create_symlink()` are exported GPL helpers wrapping the internal `securityfs_create_dentry()`.
- `securityfs_remove()` recursively removes a previously created dentry and releases the pinned singleton mount when root children disappear.
- `fs_type`, `securityfs_context_ops`, and `securityfs_super_operations` define the pseudo filesystem using `get_tree_single()`, `simple_fill_super()`, and `kill_anon_super()`.
- Static `mount` and `mount_count` track the pinned securityfs instance for root-level objects.
- Under `CONFIG_SECURITY`, `lsm_read()` lazily builds a comma-separated active LSM string from `lsm_idlist`.

## Control flow
Initialization creates the sysfs mount point `kernel_kobj/security`, registers the filesystem, and then creates the optional `lsm` file. Creation calls pin the filesystem when no parent is supplied, allocate an inode, start dentry creation with `simple_start_creating()`, initialize type-specific inode operations, and publish via `d_make_persistent()`. Removal pins the filesystem for the operation, calls `simple_recursive_removal()`, and decrements the mount reference for root children through `remove_one()`.

## Dependencies
The implementation depends on VFS simple filesystem helpers, fs context APIs, sysfs mount-point helpers, LSM state from `lsm.h`, and standard inode/file operation primitives. Symlink cleanup depends on `securityfs_free_inode()` freeing `inode->i_link` for symlink inodes.

## Integration points
Integrity code uses `securityfs_create_dir()` and `securityfs_create_file()` to create `/sys/kernel/security/integrity`, `/ima`, and `/evm` entries. Other LSMs can create files or directories directly under securityfs and must remove them explicitly.

## Risks
The API places cleanup responsibility on callers; leaked dentries keep the singleton mount pinned. `lsm_read()` stores a static string permanently after first read, so it assumes the active LSM list does not change. Symlink targets are stored in `i_link`, so custom symlink operations with `target == NULL` must manage their own link semantics.

## Test/build signals
Build coverage comes from securityfs users and `CONFIG_SECURITYFS`/security subsystem builds. Runtime signals are successful registration of `securityfs`, presence of `/sys/kernel/security`, and readable `lsm` contents when `CONFIG_SECURITY` is enabled. Error paths log mount-point or filesystem-registration failures through return codes rather than extensive diagnostics.
