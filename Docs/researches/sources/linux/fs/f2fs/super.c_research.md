# Research: sources/linux/fs/f2fs/super.c

## Purpose

`super.c` is the F2FS mount, remount, unmount, superblock, quota, fscrypt, fs-verity, NFS export, and module lifecycle hub. It translates VFS `fs_context` mount parameters into `struct f2fs_mount_info`, validates on-disk superblock/checkpoint state, constructs `struct f2fs_sb_info`, starts and stops background services, and registers the `f2fs` filesystem type.

## Important APIs and Data Structures

- `struct f2fs_fs_context` wraps mount-time `struct f2fs_mount_info`, a specification mask, quota name mask, and context-local parsed options before they are applied to a live `struct f2fs_sb_info`.
- `f2fs_param_specs[]` defines the accepted mount/remount parameters, including GC, discard, xattr, quota, encryption, checkpoint, compression, ATGC, memory, error, and lookup mode options.
- `f2fs_sops` provides VFS super operations such as inode allocation/freeing, dirty inode handling, `put_super`, `sync_fs`, `freeze`, `unfreeze`, `statfs`, option display, quota hooks, and dquot accessors.
- `f2fs_cryptops`, `f2fs_export_ops`, and `f2fs_fs_type` connect F2FS to fscrypt, NFS export, and VFS filesystem registration.
- Quota operations are exposed through `f2fs_quota_operations` and `f2fs_quotactl_ops` when quota support is enabled.
- Superblock helpers such as `read_raw_super_block()`, `sanity_check_raw_super()`, `f2fs_sanity_check_ckpt()`, `f2fs_scan_devices()`, and `f2fs_commit_super()` mediate on-disk metadata validation and persistence.

## Control Flow

Mount begins with `f2fs_init_fs_context()`, which installs `f2fs_context_ops`. `f2fs_parse_param()` parses each mount option into the context and tracks explicitly specified settings in `spec_mask`. `f2fs_get_tree()` delegates block-device mounting to `get_tree_bdev()` and `f2fs_fill_super()`.

`f2fs_fill_super()` allocates `struct f2fs_sb_info`, initializes locks and counters, reads and validates the raw superblock, sets defaults, checks and applies parsed options, configures VFS operation tables, loads checkpoint metadata, scans devices, builds core managers, reads meta/node/root inodes, registers sysfs/proc entries, enables quotas, performs orphan and fsync-data recovery, starts checkpoint/GC/discard-related services, joins the shrinker, tunes parameters, and reports the mounted checkpoint version.

Remount goes through `f2fs_reconfigure()` and `__f2fs_remount()`. That path revalidates option changes, applies compatible updates, handles read-only/read-write transitions, starts or stops GC, discard, flush, and checkpoint threads, toggles checkpoint-disable state, and restores old options on failure.

Unmount goes through `kill_f2fs_super()` and `f2fs_put_super()`. These paths stop background services, issue a final checkpoint when needed, unregister sysfs, disable quotas, release managers, destroy workqueues/caches, and drop device references. Module load and unload are handled by `init_f2fs_fs()` and `exit_f2fs_fs()`, which create and destroy global caches, sysfs, shrinkers, biosets, compression resources, xattr caches, and filesystem registration.

## Dependencies

This file depends on the Linux VFS superblock, mount API, block device, quota, fscrypt, fs-verity, NFS export, shrinker, workqueue, proc/sysfs, folio, and module subsystems. Within F2FS it calls into checkpoint, segment, node, GC, recovery, compression, iostat, extent cache, xattr, sysfs, and device-management code.

## Integration Points

- VFS mount API: `fs_context_operations`, `file_system_type`, and `super_operations`.
- On-disk format: raw F2FS superblock fields, checkpoint flags, quota inode numbers, feature flags, and multi-device descriptors.
- Feature modules: assigns `sb->s_cop`, `sb->s_vop`, `sb->s_xattr`, quota ops, and export ops based on configuration.
- Background infrastructure: starts/stops checkpoint merge, GC, discard, flush, post-read, and iostat services.
- Error handling: records stop reasons and errors, sets `SBI_NEED_FSCK`, and applies configured error behavior.

## Risks

Mount/remount option handling is high risk because parsed context state must remain consistent with live `sbi->mount_opt`, quota state, and running background threads. Recovery and checkpoint-disable transitions are especially sensitive: failures can require retrying mount, forcing fsck, or restoring previous thread/checkpoint/discard state. Multi-device and zoned-device validation depends on exact segment and zone geometry. Cleanup labels in `f2fs_fill_super()` and `init_f2fs_fs()` must remain paired with initialization order to avoid leaks or use-after-free on partial failures.

## Test and Build Signals

Build signals include successful compilation with combinations of `CONFIG_F2FS_FS`, `CONFIG_QUOTA`, `CONFIG_FS_ENCRYPTION`, `CONFIG_FS_VERITY`, `CONFIG_F2FS_FS_COMPRESSION`, `CONFIG_BLK_DEV_ZONED`, `CONFIG_UNICODE`, and fault injection options. Runtime signals include successful mount/remount/unmount, `/proc/mounts` option display from `f2fs_show_options()`, clean `dmesg` mount notices, quota enable/disable behavior, fsync-data recovery outcomes, checkpoint-disable/enable transitions, and absence of leaked sysfs/proc objects after failed mount and unmount.
