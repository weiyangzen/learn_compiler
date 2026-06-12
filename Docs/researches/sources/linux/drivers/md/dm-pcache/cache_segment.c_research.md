# Research: sources/linux/drivers/md/dm-pcache/cache_segment.c

## Purpose
`cache_segment.c` manages the persistent metadata and lifetime state for dm-pcache cache data segments. It loads and writes per-segment information, tracks generation numbers used to invalidate stale cache keys, allocates free cache segments from the cache segment bitmap, and returns segments to the free pool when the last reference drops.

## Important APIs/Data Structures
- `cache_seg_init()` initializes a `struct pcache_cache_segment` around a physical persistent-memory segment, including generic `struct pcache_segment` state and the segment control area.
- `cache_seg_set_next_seg()` links cache segments by persisting `next_seg` in `struct pcache_segment_info`.
- `get_cache_segment()` finds a free cache segment by scanning `cache->seg_map`, updates `cache->last_cache_seg`, and marks `cache->cache_full` when no free segment exists.
- `cache_seg_get()` and `cache_seg_put()` manage `cache_seg->refs`; the final put invalidates the segment.
- `struct pcache_segment_info` carries persisted flags and the next segment id.
- `struct pcache_cache_seg_gen` entries, stored in the segment control area, carry the segment generation and sequence used to identify current metadata.

## Control Flow
Initialization sets up locks, refcounts, segment addressing, and the control pointer at `PCACHE_CACHE_SEG_CTRL_OFF`. For a new cache, the metadata/control range is zeroed, generation metadata is initialized, segment info is persisted, and an empty kset marker is written at the segment data start. For an existing cache, `cache_seg_meta_load()` loads the latest valid segment info and control generation via `pcache_meta_find_latest()`.

Metadata writes use a two-slot sequence/CRC pattern: increment the sequence, calculate CRC with `pcache_meta_crc()`, advance the active index modulo `PCACHE_META_INDEX_MAX`, copy with `memcpy_flushcache()`, then issue `pmem_wmb()`. Segment invalidation increments the generation, clears the segment bit in `cache->seg_map`, clears `cache_full` if needed, kicks deferred requests, and schedules cache cleaning.

## Dependencies
This file depends on dm-pcache cache and device types from `cache.h`, `cache_dev.h`, `backing_dev.h`, and `dm_pcache.h`. It uses persistent-memory primitives (`memcpy_flushcache`, `pmem_wmb`) and shared metadata helpers from `pcache_internal.h` through included headers. Segment addressing depends on `CACHE_DEV_SEGMENT()` and cache geometry constants.

## Integration Points
The cache core uses `get_cache_segment()` when it needs append space for new cache keys or data. `cache_seg_put()` feeds the cleaner/writeback lifecycle by invalidating segments only when no cached keys reference them. `pcache_defer_reqs_kick()` ties segment availability back to the deferred request queue in `dm_pcache.c`.

## Risks
Correctness depends on strict ordering of persistent writes and matching CRC/sequence validation on load. Generation writes intentionally avoid locking based on single-threaded access assumptions; future callers that write generation metadata concurrently would break that assumption. `get_cache_segment()` returns an already initialized slot indexed by bitmap position, so callers must not assume the physical segment id is newly loaded there. Bugs in refcount ownership can prematurely invalidate a segment and make still-referenced cache keys stale.

## Test/Build Signals
This file is built as part of the dm-pcache target. Useful signals are successful kernel/module build, table construction of a new and existing pcache device, recovery after reload using valid segment metadata, cache-full behavior with deferred request replay, and cleaner/writeback tests that prove stale keys disappear after generation increments.
