# Research: sources/linux/drivers/md/dm-pcache/cache_key.c

## Purpose
`cache_key.c` implements pcache cache-key allocation, persistence, replay, RB-tree insertion, overlap fixup, invalid-key cleanup, and kset flushing. Cache keys map logical backing offsets to persistent cache-device positions.

## Important APIs/Data Structures
Public functions include `cache_key_alloc()`, `cache_key_init()`, `cache_key_get()`, `cache_key_put()`, `cache_pos_advance()`, `cache_key_decode()`, `cache_key_append()`, `cache_subtree_walk()`, `cache_subtree_search()`, `cache_key_insert()`, `clean_fn()`, `kset_flush_fn()`, `cache_replay()`, `cache_tree_init()`, `cache_tree_clear()`, and `cache_tree_exit()`. Important data structures are `pcache_cache_key`, `pcache_cache_kset_onmedia`, `pcache_cache_key_onmedia`, `pcache_cache_tree`, `pcache_cache_subtree`, and `pcache_cache_subtree_walk_ctx`.

## Control Flow
Keys are allocated from a mempool-backed slab and refcounted with `kref`. Appending a key encodes it into the per-kset on-media buffer; full or forced ksets are closed and flushed to the persistent key head, potentially writing a last-kset marker and moving to a new segment. Insertion searches the subtree, removes invalid keys, optionally walks overlaps to trim/split/delete old keys, and links the new RB node. Replay walks persisted ksets from the key tail, decodes valid keys, sets segment-map bits, rebuilds RB trees, and updates the key head. Background clean work removes keys invalidated by segment generation changes.

## Dependencies
The file depends on mempools, RB trees, krefs, spinlocks, delayed work, persistent memory flush barriers, CRC helpers from `cache.h`, segment refcount helpers, cache-device layout, and pcache stop-state checks.

## Integration Points
`cache.c` initializes the key slab, ksets, and trees, then calls `cache_replay()`. `cache_req.c` inserts and appends keys on writes and miss fills. `cache_gc.c` consumes persisted ksets and releases segment references. Writeback uses similar key trees for dirty-data processing.

## Risks
The listed source contains duplicated `if (ret)` and duplicated `walk_ctx.pre_alloc_key = cache_key_alloc(...)` lines, which may be harmless unreachable duplication or a merge artifact depending on exact compilation context. Overlap fixup mutates RB-tree contents while walking, so `SUBTREE_WALK_RET_RESEARCH` paths are critical. `cache_key_decode()` verifies data CRC only when enabled; corrupted metadata with plausible CRC can still rebuild bad mappings. Segment references must match key lifetime and replay accounting.

## Test/Build Signals
Build should catch any syntax-level merge artifacts. Runtime tests should cover every overlap shape, key splitting, invalid-key cleanup, kset close/retry on full cache, replay across last-kset segment transitions, CRC failure handling, refcount cleanup, and delayed kset flush cancellation on stop.
