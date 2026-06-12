# Research: sources/linux/fs/f2fs/debug.c

## Purpose
`debug.c` implements F2FS runtime statistics collection and debugfs reporting. It builds per-mounted-filesystem statistic state, keeps all mounted F2FS instances on a global list, calculates live status and memory-footprint counters, and exposes a `debugfs` status file when debugfs support is enabled.

## Important APIs/Data Structures
- `f2fs_build_stats(struct f2fs_sb_info *sbi)`: allocates and initializes `struct f2fs_stat_info`, per-device debug counters, and stat-related atomics in `sbi`.
- `f2fs_destroy_stats(struct f2fs_sb_info *sbi)`: removes the filesystem from the global stats list and frees debug state.
- `f2fs_create_root_stats()` and `f2fs_destroy_root_stats()`: create and remove the `debugfs` root directory and `status` file.
- `f2fs_update_sit_info(struct f2fs_sb_info *sbi)`: computes segment-valid-block distribution metrics such as bimodal distribution factor and average valid blocks in dirty sections.
- `stat_show()`: the `seq_file` renderer for the debugfs status output.
- `f2fs_stat_list` and `f2fs_stat_lock`: global list and spinlock guarding mounted-instance statistic records.
- `s_flag[]` and `ipu_mode_names[]`: display-name tables for superblock state flags and in-place update policy bits.

## Control Flow
Mount-time stats setup calls `f2fs_build_stats()`. It allocates `struct f2fs_stat_info`, allocates `struct f2fs_dev_stats` sized by the number of devices, copies static superblock geometry, initializes extent-cache hit counters and other stat atomics, stores the pointer in `sbi->stat_info`, and links the record into `f2fs_stat_list`.

When users read the debugfs `status` file, `stat_show()` locks `f2fs_stat_lock` and iterates each `f2fs_stat_info`. For each filesystem it calls `update_general_status()` to snapshot dynamic values from checkpoint, segment, node, dirty-page, extent-cache, compression, discard, direct-I/O, and checkpoint-merge state. It then emits human-readable sections for partition state, policies, utilization, current segments, multidevice status, checkpoint and GC activity, extent-cache hit ratios, async I/O pressure, dirty object counts, NAT/SIT state, user-block distribution, IPU/SSR/LFS counts, BDF, and memory usage.

`update_general_status()` is the broad live snapshot path. It refreshes geometry that may change after online resize, reads atomics and counters from the superblock, segment manager, node manager, checkpoint-merge state, flush/discard command queues, and current segment table, and delegates multidevice section aggregation to `update_multidevice_stats()`.

`update_mem_info()` calculates static and cache memory estimates. It initializes static base memory once, then recomputes dynamic cache, extent-cache, and page-cache memory every display pass.

Unmount-time cleanup calls `f2fs_destroy_stats()`, which unlinks the stat record under the global spinlock and frees the device stats and main stat object.

## Dependencies
- Requires Linux `debugfs` and `seq_file` APIs for user-visible status reporting when `CONFIG_DEBUG_FS` is enabled.
- Reads F2FS superblock, checkpoint, segment manager, node manager, GC, extent-cache, compression, flush/discard, and dirty-page state.
- Uses atomics, spinlocks, rwsem-protected data from other F2FS subsystems, and helper macros such as `F2FS_STAT()`, `SM_I()`, `SIT_I()`, `NM_I()`, `CURSEG_I()`, and segment geometry conversions.
- Multidevice reporting depends on per-device block ranges and free/dirty segment maps.

## Integration Points
- Superblock mount and unmount lifecycle integrates through `f2fs_build_stats()` and `f2fs_destroy_stats()`.
- Module or filesystem initialization integrates through `f2fs_create_root_stats()` and `f2fs_destroy_root_stats()`.
- Segment and GC code feed counters consumed here, including GC call counts, reclaimed segments, moved blocks, dirty segment counts, and current segment positions.
- Extent-cache code feeds hit totals and tree/node counts reported in the read and block-age extent-cache sections.
- I/O and checkpoint paths feed dirty-page counts, direct-I/O counts, writeback counts, flush/discard counters, checkpoint-call counters, and in-place update counts.

## Risks
- `stat_show()` gathers a wide live snapshot while holding the global stats spinlock. It avoids deep mutation, but expensive iteration over all segments and devices can make status reads nontrivial on large filesystems.
- Values are diagnostic snapshots from many subsystems with different locking and atomicity guarantees; the output is useful for trends but not a transactional filesystem state.
- Memory accounting is estimate-based and partly cached in `si->base_mem`, so structural changes after mount can require careful updates to avoid misleading output.
- Debugfs-only code is conditionally compiled; build coverage can miss display regressions when `CONFIG_DEBUG_FS` is disabled.
- Device and segment math must track online resize and multidevice layouts. Off-by-one errors would misreport segment states or device ownership.

## Test/Build Signals
- Build with and without `CONFIG_DEBUG_FS` and `CONFIG_F2FS_FS_COMPRESSION` to cover conditional reporting.
- A mounted F2FS instance should create a readable `debugfs` `f2fs/status` file when debugfs is enabled.
- Status output should remain stable while exercising checkpoint, GC, discard, flush, compression, extent cache, direct I/O, and multidevice activity.
- Mount/unmount loops should show no leaks in stat allocation or list management.
- Online resize and multidevice tests should verify refreshed geometry and per-device segment/section totals.
