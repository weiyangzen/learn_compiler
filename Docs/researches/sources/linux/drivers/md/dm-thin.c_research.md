# Research: sources/linux/drivers/md/dm-thin.c

## Purpose

This file implements the Device Mapper `thin-pool` and `thin` targets. It maps thin-provisioned logical devices onto a shared data device, manages copy-on-write snapshots, coordinates metadata updates through `dm-thin-metadata.c`, handles low-space and metadata failure modes, and exposes target table, status, message, suspend/resume, and queue-limit behavior.

## Important APIs/Data Structures

- `enum pool_mode` models pool degradation: `PM_WRITE`, `PM_OUT_OF_DATA_SPACE`, `PM_OUT_OF_METADATA_SPACE`, `PM_READ_ONLY`, and `PM_FAIL`.
- `struct pool_features` stores mode and feature bits for zeroing, discard support, discard passdown, and no-space behavior.
- `struct pool` is the shared runtime state for a thin pool: devices, metadata handle, block size, features, prison, kcopyd client, workqueue, throttle, delayed workers, deferred bio lists, prepared mapping/discard lists, active thins, deferred sets, mapping mempool, and callback function pointers selected by pool mode.
- `struct pool_c` is the `thin-pool` target context. It stores the DM target, devices, low-water threshold, and requested/adjusted feature sets.
- `struct thin_c` is the `thin` target context. It stores pool/origin devices, device id, metadata thin handle, active-thin list link, deferred bios/cells, retry-on-resume list, sorted bio tree, and lifetime refcount/completion.
- `struct dm_thin_new_mapping` describes an asynchronous mapping operation prepared by zeroing or copying data before inserting metadata.
- DM target callbacks are registered through `pool_target` and `thin_target`, with constructors, destructors, map/end_io, suspend/resume, status, message, iterate-devices, and I/O hint methods.

## Control Flow

- Module init creates the mapping slab, initializes the global pool table, and registers the `thin` and `thin-pool` targets. Exit unregisters both targets, destroys the slab, and tears down the pool table.
- `pool_ctr()` parses metadata device, data device, block size, low-water mark, and optional feature flags. It opens devices, finds or creates the shared `struct pool`, registers metadata threshold and pre-commit callbacks, and records target context.
- `thin_ctr()` parses pool device, thin id, and optional external origin. It resolves the pool mapped device through the global pool table, opens the thin metadata device, configures flush/discard/per-IO data, and links the thin into the pool's active list unless the pool is suspended.
- `thin_map()` normalizes the bio sector and delegates to `thin_bio_map()`. Bios are hooked with per-bio state, detained in the bio prison by virtual or physical cell, then either remapped to existing data, served from origin/zeroes, or deferred for provisioning.
- Provisioning allocates a data block, then schedules zeroing, internal copy, or external-origin copy using `dm_kcopyd`. Completion moves prepared mappings onto worker lists, where metadata insertion and detained bio release happen in serialized worker context.
- Shared snapshot blocks are broken on writes by detaining the physical data block, copying old contents to a new data block, and then inserting a new mapping. Shared reads can proceed while deferred sets hold quiesce references.
- Discard handling can remove mappings only in metadata or also pass discard ranges down to the data device. The passdown path splits ranges to obey bio-prison limits, waits for all I/O in the affected data ranges, removes mappings, then issues subordinate discard bios.
- `do_worker()` processes prefetches, prepared mappings, prepared discards, and deferred bios. `do_waker()` periodically wakes the worker for commits; `do_no_space_timeout()` changes queued no-space behavior to erroring bios after the module parameter timeout.
- Pool messages implement `create_thin`, `create_snap`, `delete`, `set_transaction_id`, `reserve_metadata_snap`, and `release_metadata_snap`; successful messages commit metadata.
- Suspend/resume coordinates active thin suspension, deferred I/O requeueing, periodic work cancellation, final commit, pool binding, and data/metadata device growth.

## Dependencies

- Thin metadata API from `dm-thin-metadata.h`.
- DM core target APIs, mapped-device lookup, table events, target messages, status emission, internal suspend/resume, device iteration, and per-bio data.
- `dm-bio-prison-v1` for virtual/physical range exclusion, `dm_kcopyd` for zero/copy work, `dm_io` and block-layer bio helpers for remapping, discards, flushes, and endio handling.
- Kernel infrastructure: workqueues, delayed work, mempools, slab caches, rbtrees, lists, spinlocks, mutexes, RCU, completions, refcounts, atomics, jiffies, and queue-limit handling.

## Integration Points

- `thin-pool` owns the metadata and data devices and is a singleton target for a pool mapped device. `thin` targets refer to that pool target by device path and open a metadata thin id.
- `dm-thin-metadata.c` is the authoritative persistent state layer; this file handles runtime I/O ordering, mode transitions, table messages, and metadata failure policy.
- `dm_table_event()` notifies userspace on low data space and pool mode changes so management tools can resize or repair the pool.
- Queue-limit hooks advertise pool block size, discard granularity, maximum discard sectors, and adjusted I/O limits to the block layer.
- Module parameter `no_space_timeout` controls how long queued I/O may wait in out-of-data-space mode before being failed with no-space status.

## Risks

- Pool mode transitions are central to correctness. Metadata failure calls `abort_transaction()`, sets `needs_check`, switches read-only or fail, and changes the function-pointer dispatch table; missing a pointer update can service bios incorrectly.
- Bio prison and deferred-set ordering prevents writes, copy-on-write, discard removal, and reads from racing. Changes to detain/release paths can create stale mappings or use-after-free of mapping structures.
- No-space handling has two policies: queue or error. The delayed timeout mutates `error_if_no_space`, so tests must cover both immediate and delayed behavior.
- Suspend/resume must coordinate active thin devices before clearing the pool suspended flag; otherwise bios can be processed against a pool being rebound or committed.
- Discard passdown is sensitive to queue limits and range splitting. Passing unsupported or misaligned discards down could corrupt data outside removed mappings.
- Metadata resize/growth is allowed only when `needs_check` is clear; returning to write mode while repair is required is explicitly blocked.

## Test/Build Signals

- Build signal: successful module build must resolve DM target registration, bio prison v1, kcopyd, metadata API, and all block-layer helpers; module init must register both `thin` and `thin-pool`.
- Constructor signal: valid table lines should parse devices, block size, low-water mark, and feature flags; invalid duplicate metadata/data devices, bad block sizes, invalid thin ids, or suspended pools should fail construction.
- Runtime signal: reads from unmapped blocks, writes that provision blocks, writes to shared snapshot blocks, reads from optional origin, flush/FUA, discards with and without passdown, and periodic commit should behave as expected.
- Management signal: `dmsetup message` paths for create, snapshot, delete, transaction id, and metadata snapshot reserve/release should update status and survive suspend/resume.
- Failure signal: injected allocation, copy, metadata, and out-of-space errors should switch modes, emit events, requeue or fail bios according to policy, and set `needs_check` when aborting metadata changes.
