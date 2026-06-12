# Research: sources/linux/fs/xfs/xfs_super.c

## Purpose
`xfs_super.c` is the main Linux VFS integration point for XFS. It parses mount options, initializes mount state, opens and configures devices, creates workqueues and counters, implements `super_operations`, handles remount/freeze/statfs behavior, and performs module-wide registration and teardown.

## Important APIs/Data Structures
- `xfs_fs_parameters[]` and `enum Opt_*`: table-driven mount option parser for log, realtime, quota, DAX, zoned, lifetime, and debug/error-tag options.
- `xfs_super_operations`: VFS callbacks for inode lifetime, sync, freeze, statfs, shrinker, shutdown, mount option display, and error reporting.
- `xfs_context_ops`: fs_context callbacks for parse, mount tree creation, reconfigure, and context cleanup.
- `xfs_fs_type`: Linux filesystem registration descriptor for `xfs`.
- Mount helpers: `xfs_open_devices`, `xfs_setup_devices`, `xfs_finish_flags`, `xfs_fs_fill_super`, `xfs_remount_rw`, and `xfs_remount_ro`.
- Resource helpers: cache initialization/destruction, global workqueue initialization/destruction, per-mount workqueues, per-CPU counters, inodegc state, procfs/sysctl/sysfs registration, quota setup, and debugfs setup.

## Control Flow
Module initialization starts with ondisk structure and hash tests, initializes directory state, creates slab caches and global workqueues, registers procfs and sysctl entries, creates debugfs/sysfs roots, allocates global stats, initializes scrub stats and quota, then registers the filesystem. Errors unwind each initialized layer in reverse order.

Mounting begins in `xfs_init_fs_context`, which allocates and seeds an `xfs_mount`. `xfs_fs_parse_param` records option state into that mount object. `xfs_fs_get_tree` calls `get_tree_bdev`, which leads to `xfs_fs_fill_super`: validate options, install VFS ops, open devices, allocate workqueues/counters/inodegc/stats, read and validate the superblock, configure device targets, reject unsupported feature combinations, configure VFS superblock limits, initialize realtime/filestream support, validate DAX/discard/zoned/reflink/quota state, call `xfs_mountfs`, and install the root dentry.

Unmount flows through `xfs_fs_put_super` and `xfs_kill_sb`, stopping filestreams, unmounting the filesystem, freeing realtime and superblock state, freeing stats/inodegc/counters/workqueues, flushing and invalidating devices, and finally freeing the mount object. Remount paths validate new parameters, copy debug error tags, adjust inode32/inode64 allocation state, then transition read-only/read-write by starting or stopping reservations, inodegc, blockgc, zonegc, and log work.

## Dependencies
This file includes most core XFS subsystems: mount, inode, btree, allocation, log, transactions, quota, sysfs, ondisk validation, deferred operations, realtime, zoned allocation, health monitoring, scrub stats, and many log item caches. It depends heavily on Linux VFS fs_context, superblock, block device, workqueue, slab cache, percpu counter, debugfs, sysfs, and module registration APIs.

## Integration Points
VFS calls into this file for mounting, remounting, syncing, freezing, unfreezing, statfs, inode destruction, shrinker reclaim, and device removal shutdown. Other XFS code calls exported helpers such as `xfs_flush_inodes`, `xfs_set_inode_alloc`, `xfs_reinit_percpu_counters`, and `xfs_debugfs_mkdir`. Sysfs and procfs functionality comes from `xfs_sysfs.c`, `xfs_sysctl.c`, and `xfs_stats.c`; quota integration is conditional through `xfs_qm_init` and VFS quotactl operations.

## Risks
The mount path has many ordered resources, so unwind labels must stay synchronized with initialization order. Mount option parsing stores partial state before the superblock is available, which makes validation split between early parameter checks and later feature checks. Remount intentionally ignores many immutable option changes, which can surprise users and hide requested changes. DAX, reflink, realtime, zoned, quota, and blocksize combinations have tight constraints; missed validation can lead to data integrity or crash risks. Device shutdown invalidates block device page cache to avoid stale metadata consumers, so changing that sequence can reintroduce cache coherency races.

## Test/Build Signals
Build coverage needs combinations for quota, ACLs, realtime, online scrub/repair, DAX, debug, V4 support, ASCII-CI support, sysctl, and procfs. Runtime signals include mount/remount with valid and invalid options, read-only to read-write transitions, freeze/thaw, statfs on realtime and project-quota directories, forced shutdown, sysfs/debugfs/procfs registration, DAX eligibility checks, zoned filesystem mount validation, and error-path mount injection through debug delay/error-tag facilities.
