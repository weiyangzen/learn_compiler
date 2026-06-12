# Research: sources/linux/fs/ceph/super.c

## Purpose
This file implements CephFS superblock and module lifecycle support: mount-option parsing, fs_context operations, superblock setup and sharing, client creation/destruction, cache initialization, mount/unmount flow, statfs/sync operations, forced reconnect, and module parameters.

## Important APIs/Data Structures
- `struct ceph_parse_opts_ctx` owns parsed libceph options and CephFS mount options during fs_context parsing.
- `ceph_mount_parameters[]` defines supported fs parser options.
- `ceph_super_ops` wires Ceph inode allocation, writeback, eviction, sync, statfs, option display, and forced unmount into VFS.
- `ceph_context_ops` provides `.parse_param`, `.get_tree`, `.reconfigure`, and `.free`.
- Global kmem caches such as `ceph_inode_cachep`, `ceph_cap_snap_cachep`, and `ceph_mds_request_cachep` back core CephFS allocations.
- `ceph_fs_type` registers the `ceph` filesystem.

## Control Flow
Mount setup starts in `ceph_init_fs_context()`, which allocates default mount/client option state and installs `ceph_context_ops`. `ceph_parse_mount_param()` first gives libceph a chance to parse generic options, then handles CephFS-specific values such as source syntax, monitor addresses, sizing, ACLs, cache behavior, sparse reads, and dummy encryption. `ceph_parse_source()` recognizes both old monitor-list syntax and new `name@fsid.fsname=/path` syntax.

`ceph_get_tree()` validates source and monitor requirements, creates a temporary `ceph_fs_client`, initializes the MDS client, obtains or shares a superblock with `sget_fc()`, sets backing-device readahead limits, and calls `ceph_real_mount()`. Real mounting opens the libceph session, registers fscache if requested, applies dummy encryption policy, initializes debugfs, opens the root dentry through an MDS getattr request, and marks the mount mounted.

Unmount flows through `ceph_kill_sb()`: pre-unmount MDS handling, workqueue flushing, filesystem sync, dirty-folio/stopping-blocker waits, `kill_anon_super()`, debugfs/fscache cleanup, and client destruction. Module init creates caches, initializes flock support, and registers the filesystem; exit unregisters and destroys caches.

## Dependencies
The file depends on `super.h`, `mds_client.h`, cache/crypto/subvolume-metrics headers, libceph monitor/auth/debugfs/feature APIs, VFS fs_context and superblock APIs, backing-dev setup, fscache, fscrypt, seq_file, statfs, and module parameter infrastructure.

## Integration Points
VFS calls into this file for mounting, remount/reconfigure, statfs, sync, show_options, and unmount. Ceph MDS and monitor clients call back through `extra_mon_dispatch()` for MDS map and FS map messages. Other CephFS files use the global kmem caches declared here. Subvolume metrics cache lifecycle is tied into `init_caches()` and `destroy_caches()`.

## Risks
Mount option comparison controls superblock sharing; missing an option can incorrectly share or split clients. Source syntax parsing must maintain compatibility with old and new mount formats. Unmount ordering is delicate because MDS messages can hold inode references while shutdown progresses. The stopping-blocker logic must pair increments/decrements or unmount can hang. Forced reconnect resets client address and abort state, so it depends on all cached state being invalidated correctly.

## Test/Build Signals
Build signals include successful registration of `ceph_fs_type`, cache creation, and optional fscache/fscrypt/ACL configurations. Runtime coverage should include old and new mount source syntax, option display, shared-superblock reuse, no-share behavior, remount toggles for async dirops and sparse read, statfs with and without quota df, forced umount, forced reconnect, and module parameter changes for metrics wakeups.
