# Research: sources/linux/drivers/md/dm-log-userspace-base.c

## Purpose
`dm-log-userspace-base.c` implements the `userspace` dirty-log type for Device Mapper mirrors. It delegates region state, resync decisions, and log persistence to a userspace daemon through the transfer layer, while retaining enough kernel state to batch mark/clear updates and recover from daemon restarts.

## Important APIs/Data Structures
`struct log_c` is the per-log context: it stores the target, optional log device, constructor string, UUID, local unique ID, region geometry, flush batching lists, a mempool for `dm_dirty_log_flush_entry`, integrated-flush workqueue state, and `in_sync_hint`. `_userspace_type` is the `struct dm_dirty_log_type` registered with DM. Important callbacks include `userspace_ctr()`, `userspace_dtr()`, `userspace_flush()`, `userspace_mark_region()`, `userspace_clear_region()`, `userspace_get_resync_work()`, `userspace_set_region_sync()`, `userspace_status()`, and `userspace_is_remote_recovering()`.

## Control Flow
Construction strips the UUID and optional `integrated_flush` token, builds a userspace constructor string, calls `dm_consult_userspace(DM_ULOG_CTR)`, fetches region size, optionally registers a log device returned by userspace, and initializes batching resources. Region mark and clear calls enqueue entries on protected lists. `userspace_flush()` splices those lists locally, sends grouped clear and mark requests, then commits with `DM_ULOG_FLUSH`; integrated flush can send marks as payload and delay pure-clear commits through `do_flush()`. Query callbacks synchronously consult userspace and use conservative defaults on failure.

## Dependencies
This file depends on the dirty-log API (`linux/dm-dirty-log.h`), Device Mapper target/table APIs, workqueues, mempools, spinlocks, and `dm-log-userspace-transfer.h` for `dm_consult_userspace()` and transfer initialization. It also uses request constants from `linux/dm-log-userspace.h`.

## Integration Points
`userspace_dirty_log_init()` initializes the transfer layer with `dm_ulog_tfr_init()`, creates the flush-entry slab, and registers `_userspace_type` with `dm_dirty_log_type_register()`. Mirror code reaches this implementation through the generic dirty-log callback table. Userspace daemon identity is tied to the DM UUID and a local pointer-derived LUID.

## Risks
`userspace_do_request()` loops indefinitely when the userspace server disappears, sleeping and retrying until reconnection. `clear_region()` may drop a clear request under atomic allocation pressure, causing extra future resync work. Integrated flush relies on workqueue cancellation and `sched_flush` state being kept coherent. The batching limit is tied to the transfer layer payload size and must stay compatible with connector message capacity.

## Test/Build Signals
Build requires the userspace-log transfer file and dirty-log exports. Useful runtime signals include successful `userspace` dirty-log registration, daemon reconnect logs after `-ESRCH`, correct mirror table/status output, grouped mark/clear behavior, delayed flush behavior when `integrated_flush` is used, and table events on communication failure.
