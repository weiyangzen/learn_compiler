# Research: sources/linux/drivers/md/bcache/alloc.c

## Purpose
This file implements bcache bucket allocation. It manages bucket generation invalidation, priority rescaling, reserve free lists, the background allocator thread, bucket allocation across a cache set, and open data buckets used for sector allocation.

## Important APIs/Data Structures
Important exported functions include `bch_inc_gen()`, `bch_rescale_priorities()`, `bch_can_invalidate_bucket()`, `__bch_invalidate_one_bucket()`, `bch_bucket_alloc()`, `bch_bucket_alloc_set()`, `bch_alloc_sectors()`, `bch_open_buckets_alloc()`, `bch_open_buckets_free()`, and `bch_cache_allocator_start()`. The internal `struct open_bucket` tracks an active write bucket, free sectors, last write stream, and current key.

## Control Flow
The allocator thread pulls invalidated buckets from `free_inc`, pushes them into reserve free lists, then invalidates more buckets according to replacement policy. Invalidation increments bucket generations and batches metadata persistence through `bch_prio_write()` when synchronous cache mode is active. Foreground allocation first tries ready free lists, then waits on `bucket_wait` if permitted. `bch_alloc_sectors()` selects or allocates an open data bucket, fills a key with pointers and extent size, updates write offsets, and manages bucket pin counts.

## Dependencies
The file depends on `bcache.h`, `btree.h`, kthreads, random number generation, block-device types, tracepoints, FIFO/heap helpers, bucket locks, GC wakeups, and priority-write support from other bcache files.

## Integration Points
Btree insertion, cache writes, moving GC, and metadata allocation all call into this allocator with different reserves. GC and prio-writing update the same generation and mark state that allocation consumes. Sysfs-visible replacement mode and cache sync flags influence invalidation behavior.

## Risks
Generation wrap prevention is critical; buckets near `BUCKET_GC_GEN_MAX` must not be invalidated. The allocator sleeps with careful lock release/reacquire behavior, so deadlocks are possible if callers allocate while holding incompatible btree locks. The local source has an extra opening brace in `invalidate_buckets()` and duplicated `else if` in `pick_data_bucket()`, which are build risks in this subset.

## Test/Build Signals
Build coverage comes from `CONFIG_BCACHE`. Runtime tests should exercise LRU/FIFO/random replacement, no-wait allocation failures, wait allocation wakeups, sync priority writes, GC-triggered refill, and `CACHE_SET_IO_DISABLE` allocation denial.
