# Research: sources/linux/fs/xfs/xfs_mount.c

## Purpose
`xfs_mount.c` implements XFS mount and unmount lifecycle, superblock reading and validation, UUID uniqueness, geometry setup, realtime and group initialization, log recovery orchestration, quota setup, free-space reserve accounting, shutdown-related checks, and log-incompat feature updates.

## Important APIs/Data Structures
Exported APIs include `xfs_uuid_table_free`, `xfs_sb_validate_fsb_count`, `xfs_readsb`, `xfs_set_low_space_thresholds`, `xfs_mount_reset_sbqflags`, `xfs_default_resblks`, `xfs_set_max_atomic_write_opt`, `xfs_mountfs`, `xfs_unmountfs`, `xfs_fs_writable`, `xfs_freecounter_unavailable`, `xfs_add_freecounter`, `xfs_dec_freecounter`, `xfs_freesb`, `xfs_dev_is_read_only`, `xfs_force_summary_recalc`, `xfs_add_incompat_log_feature`, `xfs_clear_incompat_log_features`, and `xfs_mod_delalloc`. Important file-local state is the global UUID xarray protected by `xfs_uuid_table_mutex`.

## Control Flow
Superblock read first uses the device sector size to read enough data, extracts the XFS sector size, rereads with verifier ops, converts the disk superblock, initializes feature bits and counters, and retains the locked superblock buffer reference. `xfs_mountfs` runs the full mount pipeline: common superblock setup, feature/alignment corrections, btree and inode geometry calculation, sysfs/debug/UUID registration, low-space threshold setup, device size and realtime initialization, directory and transaction setup, per-AG/RTG initialization, log mount and first-stage recovery, inodegc/blockgc start, metadir/root/RT inode loading, summary counter checks, optional superblock sync, quota initialization, second-stage log recovery, readonly log clean, zoned setup, reserve pools, zone GC, and atomic write maximum computation. Error labels unwind each partially initialized subsystem in reverse. `xfs_unmountfs` flushes inodegc, stops background GC, releases reserves and quotas, releases root/metadir/RT inodes, flushes dirty/reclaim state, unmounts the log, unregisters UUID/sysfs/debug resources, and frees groups. Free-counter decrement uses percpu batching, unavailable-space checks, and reserve pools to decide ENOSPC.

## Dependencies
This file depends on nearly all core XFS subsystems: superblock verification, buffers, log, transactions, inode cache, allocation, realtime allocation, directory/attribute geometry, quota, sysfs, tracepoints, rmap/refcount/reflink btrees, per-AG/RT groups, scrub stats, zone allocation, and health monitoring. It uses Linux xarrays, mutexes, percpu counters, shrinkers, and VFS freeze/read-only state.

## Integration Points
`xfs_mountfs` is called after device targets and an initial superblock have been prepared by the superblock/VFS mount layer. It calls into log recovery implemented in `xfs_log_recover.c` through log mount/finish functions, initializes mount fields consumed by pNFS and DAX failure handling, and exposes free-counter functions used by allocation paths. `xfs_add_incompat_log_feature` and `xfs_clear_incompat_log_features` coordinate persistent superblock state with log items.

## Risks
Mount error unwinding is complex; missing a cleanup label can leak inode, group, UUID, sysfs, log, or workqueue state. Recovery requires writable devices unless `norecovery` avoids replay. Free-counter reserve logic can produce premature ENOSPC if unavailable-space accounting is wrong, but avoiding over-reservation protects metadata transactions. Log-incompat feature updates write the primary superblock immediately; I/O failure forces shutdown. Atomic write option validation must match reflink/hardware capabilities and group alignment.

## Test/Build Signals
Build signals include references across many XFS subsystems and config paths for quota, realtime, zoned, scrub stats, and debug error tags. Runtime signals include successful mount/unmount under clean and dirty logs, duplicate/null UUID rejection, superblock sector reread/verifier behavior, summary counter recalculation after unclean mounts, reserve pool warnings, readonly-device rejection for write-required operations, and correct cleanup on injected failures at each mount stage.
