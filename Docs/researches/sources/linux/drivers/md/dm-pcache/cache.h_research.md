# Research: sources/linux/drivers/md/dm-pcache/cache.h

## Purpose
`cache.h` is the central pcache cache metadata and API header. It defines cache layout constants, cache-key structures, segment wrappers, persistent on-media records, request-tree walking interfaces, lifecycle functions, and inline helpers for cache modes, CRCs, positions, and key manipulation.

## Important APIs/Data Structures
Key structures include `pcache_cache_info`, `pcache_cache_pos`, `pcache_cache_segment`, `pcache_cache_tree`, `pcache_cache_key`, `pcache_cache_key_onmedia`, `pcache_cache_kset_onmedia`, `pcache_cache`, `pcache_cache_options`, `pcache_cache_ctrl`, `pcache_cache_data_head`, `pcache_cache_kset`, and `pcache_cache_subtree_walk_ctx`. The header declares lifecycle functions, key allocation/insert/append/decode, subtree walk/search, replay, segment management, flush/request handling, GC, and writeback APIs.

## Control Flow
The header models pcache as persistent key sets stored in cache segments, with request lookup through RB-tree subtrees partitioned by logical offset. Writers allocate cache data positions, insert/fix up overlapping keys, append on-media key records, and rely on GC/writeback to advance tails. Readers walk subtrees with callback hooks for before/after/overlap cases and may create backing-device requests for misses.

## Dependencies
The header includes `segment.h` and relies on `pcache_internal.h` definitions through includers for CRC constants and metadata headers. It uses kernel RB trees, krefs, workqueues, delayed work, bit operations, CRC32C, persistent memory flush helpers, and Device Mapper-related structures forward-declared or included elsewhere.

## Integration Points
All listed pcache C files include this header directly or indirectly. It links cache-device layout (`cache_dev.h`), backing I/O (`backing_dev.h`), request handling (`cache_req.c`), key replay/fixup (`cache_key.c`), garbage collection (`cache_gc.c`), and target lifecycle (`dm_pcache.c` outside this work item).

## Risks
The source shown contains a duplicated `struct pcache_cache_subtree_walk_ctx {` line, which would make the header fail to compile if present exactly as listed. Many inline helpers assume valid segment pointers and use `BUG_ON()` for invariant violations. On-media structures use host-assigned fields in places, so endian and CRC consistency are critical. Locking responsibilities are split between callers and helpers, especially around RB-tree mutation.

## Test/Build Signals
Build is the first signal because this header is widely included and syntax errors fan out quickly. Runtime validation should cover cache mode flags, GC-percent bounds, CRC verification, key tail and dirty tail persistence, key invalidation by segment generation, and subtree walking across every overlap relationship.
