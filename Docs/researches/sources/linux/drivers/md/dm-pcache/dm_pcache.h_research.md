# Research: sources/linux/drivers/md/dm-pcache/dm_pcache.h

## Purpose
`dm_pcache.h` declares the central dm-pcache target context, per-bio request object, state helpers, logging wrappers, and cross-module request/deferred-queue APIs used by the cache, backing, and cache-device layers.

## Important APIs/Data Structures
- `struct dm_pcache` aggregates the `dm_target`, `pcache_cache_dev`, `pcache_backing_dev`, `pcache_cache`, parsed options, deferred-request workqueue/list, state, in-flight count, and waitqueue.
- `struct pcache_request` carries a bio, byte offset, length, kref, return status, and list node.
- `CACHE_DEV_TO_PCACHE`, `BACKING_DEV_TO_PCACHE`, and `CACHE_TO_PCACHE` convert embedded subsystem objects back to the target context.
- `pcache_is_stopping()` checks `PCACHE_STATE_STOPPING`.
- `pcache_req_get()`, `pcache_req_put()`, and `pcache_defer_reqs_kick()` are exported within the dm-pcache source set.

## Control Flow
The header does not implement full control flow, but it defines the shared object model used by it. Per-bio work starts as a `pcache_request`, may be held by cache/backing async operations through krefs, and eventually returns through `pcache_req_put()`. The target lifecycle flips `state` from running to stopping, and worker paths use `pcache_is_stopping()` to avoid issuing new deferred work.

## Dependencies
It includes `<linux/device-mapper.h>` and `../dm-core.h`, and forward-declares dm-pcache subsystem structures to avoid pulling their full definitions into all users. Logging helpers depend on the mapped device name through `pcache->ti->table->md->name`.

## Integration Points
All dm-pcache implementation files use this header to share the target context and request protocol. Cache segment invalidation uses `pcache_defer_reqs_kick()`, backing/cache completion paths use request krefs, and device-specific code uses the container macros to reach target state and logging.

## Risks
The spelling `defered` is part of field and worker names, so cleanup must be coordinated across all users. The container macros require that subsystem objects remain embedded directly in `struct dm_pcache`; changing ownership or allocation strategy would invalidate them. `pcache_is_stopping()` is an atomic state check only and does not by itself serialize with already queued work.

## Test/Build Signals
This header is validated through all dm-pcache translation units. Build failures will expose mismatches in embedded structure definitions, request API signatures, or target state names. Runtime teardown and deferred-request tests indirectly validate the request and state contracts declared here.
