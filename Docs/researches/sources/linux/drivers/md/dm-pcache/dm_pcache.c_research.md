# Research: sources/linux/drivers/md/dm-pcache/dm_pcache.c

## Purpose
`dm_pcache.c` is the device-mapper target front end for persistent cache. It parses the table, opens cache and backing devices, starts and stops the cache stack, maps bios into `pcache_request` objects, manages deferred requests when the cache is busy or full, reports status, accepts target messages, and registers the `pcache` target module.

## Important APIs/Data Structures
- `dm_pcache_ctr()` constructs a `struct dm_pcache`, workqueue, deferred list, devices, cache state, and per-bio data size.
- `dm_pcache_dtr()` stops new work, drains deferred and in-flight requests, stops cache/backing/cache-dev layers, and releases devices.
- `dm_pcache_map_bio()` initializes per-bio `struct pcache_request` and submits it to `pcache_cache_handle_req()`.
- `pcache_req_get()`/`pcache_req_put()` wrap kref ownership for request completion.
- `pcache_defer_reqs_kick()` schedules deferred request work when segment space is available.
- `dm_pcache_message()` currently supports `gc_percent <value>`.

## Control Flow
The constructor rejects table loading onto a live mapped device, allocates `dm_pcache`, creates a target-specific workqueue, parses `<cache_dev> <backing_dev> [options]`, starts device and cache subsystems, and publishes target capabilities. Options default to writeback mode and `data_crc=false`; accepted options are `cache_mode writeback` and `data_crc true|false`.

Mapping a bio fills `pcache_request` with byte offset, length, bio pointer, refcount, and list node, increments `inflight_reqs`, and calls the cache. If the cache returns `-EBUSY`, the request is placed on `defered_req_list`. The deferred worker splices pending requests, retries them, and either re-defers or drops the request reference. Final request completion sets `bio->bi_status`, ends the bio, and wakes destructor waiters when in-flight count reaches zero.

## Dependencies
This file depends on device-mapper core APIs, Linux block/bio APIs, `cache_dev.h`, `backing_dev.h`, `cache.h`, and `dm_pcache.h`. It registers subsystem init/exit through `pcache_backing_init/exit()` and `pcache_cache_init/exit()`.

## Integration Points
The target hooks connect to device-mapper through `struct target_type dm_pcache_target`: `.ctr`, `.dtr`, `.map`, `.status`, and `.message`. The cache layer calls back into `pcache_req_put()` when async work completes, while segment invalidation calls `pcache_defer_reqs_kick()` to retry work blocked on free cache space.

## Risks
Deferred request handling is sensitive to reference ownership: the request must stay alive while queued and must complete exactly once. `pcache_defer_reqs_kick()` checks `cache_full` under `seg_map_lock`, but deferred list state has its own lock, so changes to either path need careful lock ordering. The constructor blocks live table loading, which is a functional limitation for reload-based reconfiguration. Status output references cache positions and segments directly, so it assumes cache start fully initialized those fields.

## Test/Build Signals
Signals include successful module build and `dmsetup create` with valid and invalid argument combinations. Runtime tests should cover normal read/write bios, `-EBUSY` deferral and later replay, `gc_percent` message parsing, status table/info output, and teardown waiting for in-flight requests without leaked bios.
