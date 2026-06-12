# Research: sources/linux/drivers/md/dm-rq.c

## Purpose
`dm-rq.c` implements request-based device-mapper I/O on top of blk-mq. It creates per-request DM private data, maps original requests through an immutable request-based target, handles cloned-request completion, requeue decisions, partial bio completion accounting, sysfs compatibility attributes, and blk-mq queue setup/teardown for mapped devices.

## Important APIs/Data Structures
- `struct dm_rq_target_io` is the per-request private area stored in the blk-mq request PDU. It links the mapped device, target, original request, clone request, target `map_info`, stats auxiliary state, completion byte count, and error state.
- `struct dm_rq_clone_bio_info` comes from `dm-rq.h` and is used as front padding for cloned bios so each clone bio knows its original bio and `dm_rq_target_io`.
- Module parameters `reserved_rq_based_ios`, `use_blk_mq`, `dm_mq_nr_hw_queues`, and `dm_mq_queue_depth` expose request-pool and blk-mq sizing knobs. `use_blk_mq` is retained only for userspace compatibility.
- Public/internal entry points include `dm_get_reserved_rq_based_ios()`, `dm_request_based()`, `dm_start_queue()`, `dm_stop_queue()`, `dm_mq_kick_requeue_list()`, `dm_mq_init_request_queue()`, and `dm_mq_cleanup_mapped_device()`.
- The blk-mq integration is through `dm_mq_ops`, with `.queue_rq = dm_mq_queue_rq`, `.complete = dm_softirq_done`, and `.init_request = dm_mq_init_request`.

## Control Flow
Initialization allocates `md->tag_set`, configures blk-mq stacking flags, queue depth, hardware queues, command size, and optional target per-I/O data, then binds the existing request queue with `blk_mq_init_allocated_queue()`. Each blk-mq request is initialized with `tio->md`, and immutable targets with `per_io_data_size` get `tio->info.ptr` immediately after the `dm_rq_target_io`.

When blk-mq queues a request, `dm_mq_queue_rq()` rejects suspend-blocked I/O with `BLK_STS_RESOURCE`, finds the target from `md->immutable_target` or the live table, consults target `busy()`, starts request accounting, initializes `tio`, and calls `map_request()`. `map_request()` delegates to target `clone_and_map_rq()` and handles `DM_MAPIO_SUBMITTED`, `REMAPPED`, `REQUEUE`, `DELAY_REQUEUE`, and `KILL`. Remapped requests are cloned with `blk_rq_prep_clone()`, traced, and submitted with `blk_insert_cloned_request()`.

Completion flows through clone end I/O into `dm_complete_request()` and then `dm_softirq_done()`. `dm_done()` invokes target `rq_end_io()` when appropriate, handles target-layer disabling of unsupported discard/write-zeroes, and either completes, leaves incomplete, or requeues the original request. Partial bio completion is tracked in `end_clone_bio()` with `blk_update_request()` so upper-layer completion ordering is not broken.

## Dependencies
This file depends on `dm-core.h` for `mapped_device`, live-table access, stats, mempool and reference helpers, and on `dm-rq.h` for request-based declarations. It uses blk-mq, request cloning, block trace remap events, DM target callbacks, and `dm-stats` accounting. Targets must provide request-based callbacks such as `clone_and_map_rq()` and `release_clone_rq()`.

## Integration Points
- Called from mapped-device setup to initialize request queues for request-based tables.
- Used by `dm-table.c` when allocating request-based biosets with the `dm_rq_clone_bio_info` front pad and reserved I/O count.
- Exposes queue start/stop and requeue kicking helpers for DM core and targets.
- Supplies sysfs show/store handlers for the deprecated `rq_based_seq_io_merge_deadline` attribute used by `dm-sysfs.c`.
- Feeds start/end I/O events into `dm_stats_account_io()` so request-based devices participate in DM statistics.

## Risks
- Completion ordering is subtle because clone bio completion can update the original request before clone request completion; mistakes can double-complete or under-complete requests.
- Requeue paths must undo stats and release clone resources exactly once.
- Request-based DM currently assumes a single immutable target; multi-target request splitting is not supported elsewhere in the table layer.
- The target callback contract is tight: incorrect `clone_and_map_rq()`, `rq_end_io()`, or clone release behavior can leak cloned requests or lose errors.
- Suspend races are handled by returning `BLK_STS_RESOURCE`; incorrect external queue unquiesce can cause repeated requeues.

## Test/Build Signals
- Build coverage requires blk-mq and request-based DM target code to compile with `struct dm_rq_target_io` command sizing.
- Runtime smoke signals include successful request-based table load, I/O completion, requeue under `BLK_STS_RESOURCE`, and clean unload through `dm_mq_cleanup_mapped_device()`.
- Stats can be tested with `@stats_create`/`@stats_print` on a request-based device to confirm start/end request accounting.
- Sysfs compatibility can be checked by reading and writing `rq_based_seq_io_merge_deadline`; it should always show `0` and accept writes.
