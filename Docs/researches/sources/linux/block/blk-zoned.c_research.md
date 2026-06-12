# Research: sources/linux/block/blk-zoned.c

## Purpose
`blk-zoned.c` is the block layer’s zoned-device support implementation. It provides zone reporting and management helpers, maintains cached zone conditions, enforces sequential-write ordering through zone write plugs, handles zone append emulation, and allocates per-disk resources needed to manage zoned queues safely.

## Important APIs/data structures
- `struct blk_zone_wplug`: per-zone write plug state. It tracks the disk, zone number, cached write-pointer offset, zone condition, queued bios, refcount, work item, hash/list membership, and flags (`PLUGGED`, `NEED_WP_UPDATE`, `DEAD`).
- Zone information/reporting APIs:
  - `blk_zone_cond_str()`
  - `bdev_zone_is_seq()`
  - `blkdev_report_zones()`
  - `blkdev_report_zones_cached()`
  - `blkdev_get_zone_info()`
  - `disk_report_zone()`
- Zone management APIs:
  - `blkdev_zone_mgmt()`
  - `blkdev_report_zones_ioctl()`
  - `blkdev_zone_mgmt_ioctl()`
  - `blk_zone_mgmt_bio_endio()`
  - `blk_zone_issue_zeroout()`
- Zone write plugging APIs:
  - `blk_zone_plug_bio()`
  - `blk_zone_write_plug_bio_merged()`
  - `blk_zone_write_plug_init_request()`
  - `blk_zone_append_update_request_bio()`
  - `blk_zone_write_plug_bio_endio()`
  - `blk_zone_write_plug_finish_request()`
- Per-disk resource lifecycle:
  - `disk_init_zone_resources()`
  - `disk_free_zone_resources()`
  - `blk_revalidate_disk_zones()`
  - debugfs helper `queue_zone_wplugs_show()`

## Control flow
- Reporting and management path:
  - `blkdev_report_zones()` calls the driver `report_zones` callback through `blkdev_do_report_zones()`.
  - `blkdev_zone_mgmt()` validates zoned-device status, alignment, operation type, and read-only state, then submits one or more synchronous management bios. `ZONE_RESET_ALL` is collapsed into a single special op when applicable.
  - `blkdev_report_zones_ioctl()` and `blkdev_zone_mgmt_ioctl()` adapt user ioctls to those helpers.
- Cached zone-state path:
  - `disk_set_zones_cond_array()` installs an RCU-protected condition array for all zones.
  - `blkdev_get_zone_info()` serves a single-zone report from cached conditions plus live write-plug state when possible; otherwise it falls back to a driver report.
  - `blkdev_report_zones_cached()` iterates `blkdev_get_zone_info()` to synthesize larger reports without hitting the device driver.
- Zone write plugging path for writes:
  - `blk_zone_plug_bio()` decides what to do based on bio op:
    - native zone append on devices that do not need emulation bypasses plugging but may kill stale plugs,
    - writes/write zeroes/emulated appends go through `blk_zone_wplug_handle_write()`,
    - zone reset/finish ops are validated but not plugged.
  - `blk_zone_wplug_handle_write()` finds or allocates the zone plug, validates ordering/full-zone state, optionally queues the bio, or prepares and lets it submit immediately if the zone is not already plugged.
  - `blk_zone_wplug_prepare_bio()` advances the tracked write pointer and rewrites emulated zone append into a regular write at the current write pointer.
  - Plugged bios are queued in `zwplug->bio_list`; dispatch is driven either by a per-zone work item (`blk_zone_wplug_bio_work`) or by the per-disk worker thread `disk_zone_wplugs_worker()` for queues that serialize zoned writes at depth 1.
  - Completion flows through `blk_zone_write_plug_bio_endio()` for bios or `blk_zone_write_plug_finish_request()` for requests, which drop plug references, restore emulated append opcodes, react to errors, and schedule the next plugged bio.
- Zone-management completion path:
  - `blk_zone_mgmt_bio_endio()` updates cached conditions and/or write-plug offsets on successful reset, reset-all, and finish operations.
- Revalidation/resource lifecycle:
  - `disk_init_zone_resources()` initializes locks, lists, and completions.
  - `blk_revalidate_disk_zones()` is the main probe/reformat entry point:
    - verifies zoned queue limits,
    - allocates temporary condition storage and zone resources if needed,
    - asks the driver to report all zones,
    - validates each zone via `blk_revalidate_zone_cb()`,
    - commits capacity/condition state and resizes pools through `disk_update_zone_resources()`.
  - `disk_free_zone_resources()` stops workers, destroys workqueues/hash tables/pools, clears the condition array, and resets cached capacity fields.

## Dependencies
- Driver callbacks: especially `disk->fops->report_zones()` and, for BIO-based devices, `submit_bio()`.
- Core zoned-device helpers in `linux/blkdev.h` and queue limits (`chunk_sectors`, `max_open_zones`, `max_active_zones`, append emulation flags).
- blk-mq submission, queue lifetime, and freeze helpers.
- Concurrency primitives: RCU, refcounts, mempools, workqueues, kthreads, completions, spinlocks.
- Tracing in `trace/events/block.h`.
- Debugfs support via `blk-mq-debugfs`.

## Integration points
- Exposed broadly to drivers and generic block code through exported symbols for zone reporting, revalidation, management, zeroout, and plugging.
- `blk.h` wraps several of these functions into inline endio/finish hooks used from generic completion paths.
- Queue registration and revalidation paths depend on this file to attach per-disk zoned resources before normal write traffic begins.
- User ABI integration exists through the `BLKREPORTZONE*`, `BLKRESETZONE`, `BLKOPENZONE`, `BLKCLOSEZONE`, and `BLKFINISHZONE` ioctl handlers.
- Native zone append devices and emulated zone append devices both pass through here, but with different branches and cache invalidation rules.

## Risks
- This file is heavily stateful. The `blk_zone_wplug` refcount/flag model must remain consistent across submission, completion, reset/finish operations, and RCU hash removal. Bugs here are likely to be memory-lifetime bugs or write-ordering violations.
- Zone append emulation rewrites bio opcodes and sectors in place. Completion code has to restore the original semantics exactly, especially for users relying on append-result sectors.
- Error handling deliberately marks plugs `NEED_WP_UPDATE` and may abort all queued bios for a zone. That is correct for consistency, but it means one failed write can invalidate cached state until the user performs report/reset/finish recovery.
- The code supports both blk-mq and BIO-based devices, with separate completion/unplug paths. Divergence between those two paths is a maintenance risk.
- Revalidation correctness depends on strict assumptions: full zone coverage, constant zone size except final zone, valid capacities, and condition/type compatibility. Devices that violate these assumptions are rejected.

## Test/build signals
- Build gating: active implementation requires `CONFIG_BLK_DEV_ZONED`; `blk.h` provides stubs when disabled.
- Exported symbols show intended external use:
  - `blk_zone_cond_str`
  - `bdev_zone_is_seq`
  - `blkdev_report_zones`
  - `blkdev_zone_mgmt`
  - `disk_report_zone`
  - `blkdev_get_zone_info`
  - `blkdev_report_zones_cached`
  - `blk_zone_plug_bio`
  - `blk_revalidate_disk_zones`
  - `blk_zone_issue_zeroout`
- Debug/diagnostic signals:
  - tracepoints for zone plugging and append result propagation
  - `queue_zone_wplugs_show()` under `CONFIG_BLK_DEBUG_FS`
  - many `WARN_ON_ONCE()` checks for impossible states, invalid bio patterns, and queue assumptions
- Worker setup and teardown (`alloc_workqueue`, `kthread_create`, `kthread_stop`, `rcu_barrier`) are key lifecycle signals to verify in testing.
