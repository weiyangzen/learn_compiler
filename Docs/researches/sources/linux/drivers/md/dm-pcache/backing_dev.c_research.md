# Research: sources/linux/drivers/md/dm-pcache/backing_dev.c

## Purpose
`backing_dev.c` implements asynchronous I/O submission and completion handling for pcache requests against the backing block device. It supports cloned upper bios and kernel-memory-backed bios, with mempool-backed request allocation for forward progress.

## Important APIs/Data Structures
The file manages two global slab caches, `backing_req_cache` and `backing_bvec_cache`. Public functions include `backing_dev_start()`, `backing_dev_stop()`, `backing_dev_req_create()`, `backing_dev_req_alloc()`, `backing_dev_req_init()`, `backing_dev_req_submit()`, `backing_dev_req_end()`, `backing_dev_flush()`, `pcache_backing_init()`, and `pcache_backing_exit()`. It operates on `struct pcache_backing_dev` and `struct pcache_backing_dev_req` from `backing_dev.h`.

## Control Flow
Startup initializes request and bvec mempools, submission/completion lists, locks, work items, inflight counters, and backing device size. Request allocation chooses cloned-upper-bio mode or kernel-memory mode. Submission can be direct or queued to `req_submit_work`. Bio completion records the status, moves the request to `complete_list`, and queues `req_complete_work`, which calls `backing_dev_req_end()` for cleanup and upper-request reference release. Stop waits for inflight requests, flushes work, and tears down mempools.

## Dependencies
This file depends on block bio APIs, Device Mapper device references stored in `dm_pcache`, pcache request refcounting (`pcache_req_get()`/`pcache_req_put()`), pcache workqueue access through `BACKING_DEV_TO_PCACHE()`, mempools, slab caches, spinlocks, and wait queues.

## Integration Points
`cache_req.c` creates backing requests for cache misses and writeback-like kernel-memory transfers. The top-level pcache lifecycle calls `pcache_backing_init()`/`pcache_backing_exit()` at module scope and `backing_dev_start()`/`backing_dev_stop()` per target instance. Completion callbacks are supplied by cache request code through `pcache_backing_dev_req_opts`.

## Risks
Inflight accounting must balance all allocation and end paths or `backing_dev_stop()` can hang. `bio_map()` BUGs if pages cannot be added, making malformed size/vector assumptions fatal. Kernel-memory bios over vmalloc memory depend on page mapping and cache flushing behavior. Direct submission bypasses the serialized workqueue path and must still obey request lifetime rules.

## Test/Build Signals
Build requires prototypes from `backing_dev.h`, `cache.h`, and `dm_pcache.h`. Runtime signals include successful slab/mempool creation, no inflight wait hang on teardown, correct upper bio completion status propagation, successful cache-miss reads through cloned bios, and kernel-memory request mapping for vmalloc and non-vmalloc buffers.
