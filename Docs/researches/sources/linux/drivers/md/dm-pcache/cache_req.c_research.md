# Research: sources/linux/drivers/md/dm-pcache/cache_req.c

## Purpose
`cache_req.c` implements pcache read, write, flush, cache-miss, and data allocation handling. It maps upper bios to cached data where possible and generates backing-device requests for missing ranges.

## Important APIs/Data Structures
The public API is `pcache_cache_handle_req()` plus `pcache_cache_flush()` and `miss_read_end_work_fn()` declaration linkage from `cache.h` though this file defines the request path functions shown. Private helpers include `cache_data_alloc()`, `cache_copy_from_req_bio()`, `cache_copy_to_req_bio()`, `miss_read_end_req()`, `cache_miss_req_alloc()`, `cache_miss_req_init()`, read-overlap callbacks, `read_walk_finally()`, `read_walk_done()`, `cache_read()`, and `cache_write()`. It uses `pcache_request`, `pcache_cache_key`, `pcache_backing_dev_req`, and `pcache_cache_subtree_walk_ctx`.

## Control Flow
Flush requests close all ksets. Reads build a temporary key for the requested logical range, walk the appropriate RB-tree subtree, copy valid cached ranges into the upper bio, and allocate/submit backing requests for misses. Miss completions may allocate cache space, copy backing data into cache, mark placeholder keys clean, and append persistent key records. Writes split requests by subtree and segment capacity, allocate cache data, copy bio contents into the cache device, insert/fix up the key tree, and append key metadata, forcing close on FUA.

## Dependencies
The file depends on cache-key tree walking from `cache_key.c`, segment copy helpers, backing-device request allocation/submission from `backing_dev.c`, per-CPU data heads, segment allocation/refcount helpers, bio flags, spinlocks, and pcache request refcounting through backing request cleanup.

## Integration Points
The top-level pcache target calls `pcache_cache_handle_req()` for each upper bio. `backing_dev.c` calls `miss_read_end_req()` as a request completion callback. `cache_key.c` supplies the overlap-walk engine and persistent key append operation. `cache_gc.c` and writeback later consume the metadata created here.

## Risks
The listed source contains an apparent duplicated parameter in `cache_miss_req_init()` and an extra closing brace after `read_walk_finally()`, both of which would be compile-time errors if exact. Request splitting must respect subtree boundaries and segment boundaries. Empty placeholder keys coordinate concurrent misses and writes; incorrect deletion/refcount handling can complete reads with stale or missing data. `cache_copy_to_req_bio()` rejects keys whose segment generation changed mid-read, requiring tree repair and retry.

## Test/Build Signals
Build should flag the duplicated parameter and extra brace. Runtime tests should cover full cache hits, full misses, all overlap cases, concurrent read miss and write overwrite, FUA write forced kset close, PREFLUSH flush behavior, segment rollover during writes, and backing read error cleanup.
