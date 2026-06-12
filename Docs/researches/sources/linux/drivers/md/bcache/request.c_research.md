# Research: sources/linux/drivers/md/bcache/request.c

## Purpose
`request.c` is the main block IO entry point for bcache cached devices and flash-only cache devices. It decides whether to hit cache, miss to backing storage, bypass, write through, write back, invalidate, journal keys, and insert data into the btree.

## Important APIs/Data Structures
- Global `struct kmem_cache *bch_search_cache` backs per-request `struct search` allocations.
- `struct search` holds request closure state, cloned bio/bbio, original bio, cache-miss bio state, target bcache device, flags, original accounting state, btree operation, and embedded `data_insert_op`.
- Data insertion is driven by `CLOSURE_CALLBACK(bch_data_insert)` and helpers `bch_data_insert_start()`, `bch_data_insert_keys()`, invalidation, and error conversion.
- Public request APIs: `cached_dev_submit_bio()`, `flash_dev_submit_bio()`, `bch_cached_dev_request_init()`, `bch_flash_dev_request_init()`, `bch_get_congested()`, `bch_request_init()`, and `bch_request_exit()`.
- Device-specific `cache_miss` callbacks differ for cached devices and flash-only devices.

## Control Flow
- `bch_data_insert()` initializes a keylist, takes a bio reference, writes data to allocated cache sectors unless bypassing, builds bkeys, optionally computes checksums, submits cache writes, journals non-replacement keys, inserts keys into the btree, and loops until the input bio is consumed.
- Insert errors for non-writeback/non-replacement writes strip pointers and insert invalidation keys, ensuring stale cache ranges are invalidated even if data writes failed.
- Bypass decisions reject detach/discard, full cache pressure, cache mode none/writearound writes, selected readahead/background IO, unaligned IO, debug torture, sequential streams, or congestion; skipped sectors are accounted.
- Cache lookup maps btree keys from the request start, submits cache reads for hits, handles gaps through the device `cache_miss` callback, marks dirty hits, and ends with an artificial end key when requested.
- Cached-device read miss handling may allocate bounce pages, read backing data into both the original request and an insert bio, set up a replace key with `bch_btree_insert_check_key()`, and later insert the missed data into cache.
- Read completion retries clean recoverable cache read failures from the backing device, optionally verifies data, updates cache accounting, completes the original bio, and finishes any cache-miss insertion.
- Cached-device writes choose bypass, writeback, or writethrough based on overlap with writeback/moving-GC keys, discard semantics, `should_writeback()`, cache mode, and bypass policy; they submit backing IO as needed and always route cache indexing through `bch_data_insert()`.
- Flash-device IO uses cache lookup for reads, writeback-style cache insertion for writes, zero-fill for misses, and metadata journaling for flush-only bios.

## Dependencies
- Internal headers: `bcache.h`, `btree.h`, `debug.h`, `request.h`, and `writeback.h`.
- Uses journal APIs, btree insertion/map APIs, extent key operations through btree, stats accounting, writeback controls, common bbio IO helpers, bio split/clone/allocation helpers, closures, mempools, and tracepoints.
- Kernel dependencies include block-layer bio accounting, backing-device limits, hashes, random numbers, task IO tracking fields, and module cache creation.

## Integration Points
- Block layer calls `cached_dev_submit_bio()` or `flash_dev_submit_bio()` via device make-request style hooks configured elsewhere.
- `movinggc.c` uses `bch_data_insert()` with replacement semantics to relocate extents.
- `journal.c` is called by insertion and flush-only metadata paths.
- `stats.c` functions are called to record hits, misses, collisions, and bypassed sectors.
- `writeback.h` helpers and cached-device writeback state decide dirty writeback behavior and overlap handling.

## Risks
- Closure and bio reference ownership is intricate; missed `bio_put()` or closure returns can leak or complete too early.
- Replacement-key checks intentionally insert temporary check keys and can return `-EINTR`; lookup iterators must restart correctly.
- Read recovery is unsafe for dirty data and is disabled when dirty data may have been read.
- Bypass policy combines cache fullness, sequential detection, readahead policy, congestion, and mode flags; regressions can silently destroy hit rates or overload cache devices.
- Writeback flush handling uses separate backing flush bios for PREFLUSH writes; status selection is subtle.
- Cache insert keylists are bounded to journal write capacity to avoid journal deadlock.

## Test/Build Signals
- Build signals include successful creation/destruction of `KMEM_CACHE(search)` and callback compatibility with `request.h`.
- Runtime tracepoints include request start/end, read hit/miss, write, cache insert, bypass sequential, bypass congested, read retry, and GC copy callers.
- Tests should cover cached reads with hits/misses, dirty read error recovery refusal, writethrough/writeback/writearound/none modes, discard, flush-only bios, congestion bypass, sequential bypass, cache insert allocation failure, flash-only reads/writes, and moving-GC replacements.
