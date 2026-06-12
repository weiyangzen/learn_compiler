# Research: sources/linux/mm/backing-dev.c

## Purpose

`backing-dev.c` manages `struct backing_dev_info` registration, lifetime, sysfs/debugfs exposure, and writeback context setup. With cgroup writeback enabled, it also creates and tears down per-memcg/per-blkcg `bdi_writeback` instances and coordinates their offline cleanup.

## Important APIs and Data Structures

- Global state includes `noop_backing_dev_info`, `bdi_lock`, `bdi_id_cursor`, `bdi_tree`, `bdi_list`, and the global writeback workqueue `bdi_wq`.
- Public/exported APIs include `bdi_alloc()`, `bdi_register()`, `bdi_unregister()`, `bdi_put()`, `inode_to_bdi()`, and `bdi_dev_name()`.
- Lookup and lifecycle helpers include `bdi_init()`, `bdi_get_by_id()`, `bdi_register_va()`, `bdi_set_owner()`, `release_bdi()`, `wb_init()`, `wb_shutdown()`, and `wb_exit()`.
- Sysfs attributes expose `read_ahead_kb`, min/max ratios, min/max bytes, `stable_pages_required`, and `strict_limit`.
- Debugfs support exposes per-BDI stats and per-cgroup-writeback stats when `CONFIG_DEBUG_FS` is enabled.
- Cgroup writeback data structures include `bdi->cgwb_tree`, `bdi->wb_list`, `cgwb_lock`, `offline_cgwbs`, and `cgwb_release_wq`.

## Control Flow

Early init registers the `bdi` class through `postcore_initcall()` and allocates the shared `writeback` workqueue through `subsys_initcall()`. A driver allocates and initializes a BDI, registers it to create a class device, attach debugfs entries, add it to the rb-tree/list indexes, and mark the root writeback registered.

Writeback state initialization sets inode lists, bandwidth defaults, work items, fprop counters, and per-cpu counters. Unregistration removes the BDI from global lookup, shuts down root writeback work, unregisters cgroup writebacks, resets min-ratio contribution, removes debugfs/sysfs device state, and drops owner references.

With `CONFIG_CGROUP_WRITEBACK`, `wb_get_create()` looks up or creates a per-memcg writeback. Creation verifies blkcg association under `cgwb_lock`, initializes the writeback, links it into the BDI radix tree and cgroup lists, and pins cgroup references. Offline paths kill matching writebacks, move them to `offline_cgwbs`, and schedule cleanup that switches attached inodes before final release.

## Dependencies

The file depends on block device, cgroup, memcg, writeback, device, debugfs, RCU, workqueue, percpu counter, fprop, radix tree, rb-tree, and tracepoint infrastructure. Conditional sections depend on `CONFIG_DEBUG_FS`, `CONFIG_CGROUP_WRITEBACK`, and `CONFIG_BLOCK`.

## Integration Points

Filesystems and block devices use BDIs to describe writeback and readahead behavior. The writeback subsystem schedules work on `bdi_wq` and uses `bdi_writeback` state for dirty inode processing. Memcg/blkcg code calls `wb_memcg_offline()` and `wb_blkcg_offline()`. `inode_to_bdi()` connects inodes and block-device inodes to the correct backing device.

## Risks

Lifetime and concurrency are the main risks. `bdi_tree` and `bdi_list` require `bdi_lock` plus RCU visibility rules; cgroup writeback lists require `cgwb_lock`; writeback work must be drained before freeing counters and references. Race handling around blkcg association changes can kill and recreate writebacks. Sysfs stores must validate user input and preserve global min/max ratio accounting. Unregister must happen before final `bdi_put()`.

## Test and Build Signals

Build signals include successful configs with and without `CONFIG_DEBUG_FS`, `CONFIG_CGROUP_WRITEBACK`, `CONFIG_BLOCK`, `CONFIG_MEMCG`, and `CONFIG_BPF_SYSCALL`. Runtime signals include BDI class devices under sysfs, debugfs `bdi` stats when enabled, correct dirty/writeback accounting, successful cgroup writeback creation and offline cleanup, no lingering delayed work on unregister, and stable lookup behavior from `bdi_get_by_id()`.
