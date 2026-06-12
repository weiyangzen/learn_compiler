# Research: sources/linux/fs/f2fs/sysfs.c

## Purpose

`sysfs.c` exposes F2FS runtime controls, counters, feature flags, and diagnostics through `/sys/fs/f2fs` and `/proc/fs/f2fs`. It provides generic show/store dispatch for per-superblock attributes, global feature and tuning attributes, per-mount statistics, and proc seq-file dumps for segment, discard, disk map, donation, iostat, and fault-injection state.

## Important APIs and Data Structures

- `struct f2fs_attr` describes per-superblock sysfs attributes with an embedded `struct attribute`, show/store callbacks, target structure type, offset, size, and optional id.
- `struct f2fs_base_attr` describes global base attributes for feature and tuning directories.
- `__struct_ptr()` maps attribute structure ids such as `GC_THREAD`, `SM_INFO`, `DCC_INFO`, `NM_INFO`, `F2FS_SBI`, `STAT_INFO`, `CPRC_INFO`, and `ATGC_INFO` to the matching in-memory object.
- Attribute macros such as `F2FS_RO_ATTR`, `F2FS_RW_ATTR`, `F2FS_GENERAL_RO_ATTR`, `F2FS_FEATURE_RO_ATTR`, `F2FS_SB_FEATURE_RO_ATTR`, and `F2FS_TUNE_RW_ATTR` declare large sets of sysfs nodes with consistent metadata.
- `f2fs_kset`, `f2fs_feat`, and `f2fs_tune` implement global `/sys/fs/f2fs`, `/sys/fs/f2fs/features`, and `/sys/fs/f2fs/tuning` objects.
- Per-mount objects include `s_kobj`, `s_stat_kobj`, and `s_feature_list_kobj` in `struct f2fs_sb_info`.

## Control Flow

`f2fs_init_sysfs()` registers the `f2fs` kset under `fs_kobj`, creates global `features` and `tuning` kobjects, and creates the `/proc/fs/f2fs` root. `f2fs_register_sysfs()` is called during mount to add a per-superblock sysfs directory named from `sb->s_id`, then nested `stat` and `feature_list` directories, followed by proc entries for the same mount.

Attribute reads flow through `f2fs_attr_show()` or specialized stat/feature/base show dispatchers. Most per-superblock attributes call `f2fs_sbi_show()`, which either handles named special cases such as `extension_list`, `ckpt_thread_ioprio`, compression counters, GC segment counters, atomic write counters, and checkpoint call counters, or reads a typed integer by offset through `__sbi_show_value()`.

Attribute writes flow through `f2fs_attr_store()` and `f2fs_sbi_store()`. `__sbi_store()` parses numeric values or special string formats and validates range/feature constraints before changing live state. Special stores update extension lists with superblock commits, checkpoint thread I/O priority, fault injection fields, reserved blocks, discard policy values, GC urgent/idle modes, iostat controls, compression counters, ATGC knobs, atomic write counters, read-ahead, age thresholds, IPU policy, directory level, allocation hints, and priority controls.

`f2fs_unregister_sysfs()` removes the per-mount proc subtree, puts kobjects, and waits for completion callbacks. `f2fs_exit_sysfs()` removes global objects during module exit.

## Dependencies

This file depends on Linux sysfs/kobject/kset, procfs, seq_file, capability checks, I/O priority helpers, and per-superblock lifetime completion primitives. Inside F2FS it depends on `struct f2fs_sb_info`, segment manager data, node manager data, discard command control, GC thread state, ATGC state, compression statistics, iostat support, feature flag helpers, and fault injection state.

## Integration Points

- `super.c` calls `f2fs_init_sysfs()` at module initialization, `f2fs_register_sysfs()` during mount, `f2fs_unregister_sysfs()` during teardown, and `f2fs_exit_sysfs()` during module exit.
- Sysfs store paths directly influence runtime GC, discard, checkpoint, compression, allocation, read-ahead, atomic write, priority, and tuning behavior.
- Proc seq files expose low-level segment maps and lists used by diagnostics and tests.
- Feature-list attributes mirror on-disk superblock feature bits, while global feature attributes advertise kernel-supported F2FS capabilities.

## Risks

Most writable attributes mutate live filesystem policy, so range checks and feature gates are critical. Offset-based generic access requires correct `struct_type`, offset, and size metadata; mismatches can corrupt unrelated state. Some stores wake kernel threads or change thread priority, requiring valid thread pointers and permission checks. Proc seq-file iteration over segment and inode lists must tolerate concurrent filesystem activity. Kobject release completions must stay balanced with initialization errors to avoid hangs or leaked sysfs entries.

## Test and Build Signals

Build signals depend on conditional options such as `CONFIG_F2FS_STAT_FS`, `CONFIG_F2FS_IOSTAT`, `CONFIG_F2FS_FAULT_INJECTION`, `CONFIG_F2FS_FS_COMPRESSION`, `CONFIG_BLK_DEV_ZONED`, `CONFIG_FS_VERITY`, `CONFIG_FS_ENCRYPTION`, and Unicode support. Runtime signals include presence of `/sys/fs/f2fs/features`, `/sys/fs/f2fs/tuning`, per-mount sysfs nodes, per-mount proc entries, successful reads of counters/features, rejection of out-of-range writes with `-EINVAL`, correct behavior of GC/discard/iostat tuning writes, and clean removal after unmount.
