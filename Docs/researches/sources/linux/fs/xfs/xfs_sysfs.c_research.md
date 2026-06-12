# Research: sources/linux/fs/xfs/xfs_sysfs.c

## Purpose
`xfs_sysfs.c` implements XFS sysfs kobject types and attributes for per-mount directories, global and per-mount stats, debug knobs, log state, metadata I/O error policy, and zoned filesystem state. It provides the sysfs object model used by module initialization and mounted filesystems.

## Important APIs/Data Structures
- `struct xfs_sysfs_attr`: wraps a sysfs `attribute` with XFS-specific show/store callbacks.
- `xfs_sysfs_ops`: dispatches generic sysfs show/store to `struct xfs_sysfs_attr`.
- Kobject types: `xfs_mp_ktype`, `xfs_dbg_ktype` under `DEBUG`, `xfs_stats_ktype`, `xfs_log_ktype`, `xfs_error_cfg_ktype`, `xfs_error_ktype`, and `xfs_zoned_ktype`.
- Stats attributes: `stats` and `stats_clear`.
- Debug attributes: `bug_on_assert`, `log_recovery_delay`, `mount_delay`, `always_cow`, `pwork_threads`, `larp`, `bload_leaf_slack`, and `bload_node_slack`.
- Log attributes: `log_head_lsn`, `log_tail_lsn`, `reserve_grant_head_bytes`, and `write_grant_head_bytes`.
- Error attributes: `max_retries`, `retry_timeout_seconds`, and `fail_at_unmount`.
- Zoned attributes: `max_open_zones`, `nr_open_zones`, and `zonegc_low_space`.
- Public helpers: `xfs_mount_sysfs_init`, `xfs_mount_sysfs_del`, and `xfs_error_get_cfg`.

## Control Flow
All sysfs reads and writes pass through `xfs_sysfs_object_show` and `xfs_sysfs_object_store`, which recover the XFS wrapper attribute and invoke its callbacks. Stats reads call `xfs_stats_format`; stats clear accepts only value `1` and calls `xfs_stats_clearall`. Debug stores parse integers or booleans and update `xfs_globals`, with bounds for delays and pwork thread count. Log reads sample log head/tail and grant heads.

Per-mount sysfs initialization creates `.../xfs/<dev>/`, then child `stats`, `error`, metadata error policy directories, and a zoned directory for zoned realtime filesystems. Error class initialization creates errno-specific kobjects and initializes retry policy defaults. Teardown removes zoned, error cfg, metadata, error, stats, and mount kobjects in reverse order. `xfs_error_get_cfg` maps negative or positive errno values to the configured per-mount error policy entry.

## Dependencies
This file depends on Linux kobject/sysfs APIs, XFS stats formatting, log internals, mount structures, zone information, and error configuration structures. It uses `xfs_sysfs_release` and `xfs_sysfs_init` helpers from `xfs_sysfs.h` and runtime feature checks for `CONFIG_XFS_RT`, zoned filesystems, and `DEBUG`.

## Integration Points
`xfs_super.c` creates the global XFS kset and registers global stats and debug kobjects during module initialization. Per-mount setup elsewhere calls `xfs_mount_sysfs_init` after the mount is sufficiently initialized and `xfs_mount_sysfs_del` during teardown. Metadata I/O error retry code calls `xfs_error_get_cfg` to select retry behavior. Zoned GC uses `zonegc_low_space` updates to wake the GC worker.

## Risks
Sysfs lifetime is sensitive: each kobject uses completion-based release, so deletion order must match creation and all children must be removed before parents. `xfs_mount_sysfs_del` iterates all error classes and errno slots, assuming they were initialized; creation failures must unwind carefully. Writable debug and error-policy attributes directly affect global or per-mount behavior, so parsing and bounds checks are important. Zoned `max_open_zones` subtracts `XFS_OPEN_GC_ZONES`, so callers must ensure the stored maximum includes reserved GC zones.

## Test/Build Signals
Build combinations should cover `DEBUG`, `CONFIG_XFS_RT`, and zoned feature availability. Runtime signals include reading global and per-mount stats, clearing stats via sysfs, reading log LSN/grant attributes, changing metadata retry policy, toggling `fail_at_unmount`, mounting and unmounting with sysfs cleanup checks, and changing `zonegc_low_space` on a zoned filesystem to verify GC wakeups.
