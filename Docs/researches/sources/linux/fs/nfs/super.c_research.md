# Research: sources/linux/fs/nfs/super.c

## Purpose
This file owns NFS client superblock lifecycle, filesystem registration, mount option display, mount negotiation, superblock sharing, remount validation, statfs, unmount shutdown, and NFSv4 module parameters kept for client compatibility.

## Important APIs/data structures
- `nfs_sops` is the exported `struct super_operations` for NFS superblocks.
- `register_nfs_fs` and `unregister_nfs_fs` register NFS/NFSv4 filesystems, sysctls, ACL shrinker, and server-side-copy hooks.
- `nfs_try_get_tree` and `nfs_get_tree_common` create or share superblocks from `struct fs_context`.
- `nfs_fill_super`, `nfs_compare_super`, and related helpers set VFS properties and decide cache sharing.
- Module parameters include callback settings, idmap timeout, session slots, implementation ID, lost-lock recovery, and delay retransmit behavior.

## Control flow
Mounting optionally contacts mountd through `nfs_request_mount`, verifies or selects an auth flavor, creates an `nfs_server`, then calls `nfs_get_tree_common`. The common path enforces `noac` synchronous mounts, calls `sget_fc` with comparison callbacks unless unshared, initializes a fresh superblock, obtains fscache cookies, and resolves the root dentry. Remount calls `nfs_reconfigure`, syncs the filesystem, compares immutable options, and probes the server. Teardown moves sysfs naming back to a server name, kills the anonymous superblock, releases cache cookies, and frees the server.

## Dependencies
The file depends on VFS mount/superblock APIs, SunRPC transport/authentication, mountd helpers, NFS internal mount context parsing, lockd, fscache, sysfs, NFSv4 session/pNFS/delegation support, network namespaces, and the NFS SSC helper when NFSv4.2 is enabled.

## Integration points
NFS version modules call into these helpers through `try_get_tree`, `statfs`, show callbacks, and kill-super operations. `/proc/mounts` and mountstats use `nfs_show_options`, `nfs_show_devname`, `nfs_show_path`, and `nfs_show_stats`. `sysfs.c` is called when naming superblock kobjects. `sysctl.c` registration is driven from `register_nfs_fs`.

## Risks
Superblock sharing relies on exact comparisons of address, fsid, user namespace, mount flags, security options, sizes, timers, and auth flavor; mistakes cause either unsafe sharing or unnecessary separate superblocks. Auth selection deliberately avoids AUTH_NULL unless explicitly required. Unmount kills pending RPC tasks, so error handling must tolerate `-EIO`. Remount accepts binary legacy options without full checks via `skip_reconfig_option_check`.

## Test/build signals
Build signals include `CONFIG_NFS_FS`, optional `CONFIG_NFS_V4`, `CONFIG_NFS_V4_2`, and `CONFIG_NFS_FSCACHE`. Runtime validation should cover v2/v3 mountd mounts, v4 mounts, auth flavor negotiation, shared vs `nosharecache` mounts, remount validation failures, mountstats output, statfs, fscache mounts, and forced unmount behavior.
