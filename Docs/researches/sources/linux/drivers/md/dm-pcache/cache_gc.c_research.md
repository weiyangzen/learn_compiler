# Research: sources/linux/drivers/md/dm-pcache/cache_gc.c

## Purpose
`cache_gc.c` implements pcache garbage collection. It advances the persisted key tail after dirty data has moved far enough, releases segment references for obsolete keys, and frees fully consumed cache segments for reuse.

## Important APIs/Data Structures
The exported work function is `pcache_cache_gc_fn()`. Private helpers are `cache_key_gc()`, `need_gc()`, and `last_kset_gc()`. The code uses `struct pcache_cache_pos` for dirty/key tails, `pcache_cache_kset_onmedia` for persisted key sets, `pcache_cache_key_onmedia` for individual keys, and segment refcount helpers.

## Control Flow
The GC work snapshots dirty and key tails under their mutexes. `need_gc()` reads the kset at the key tail, verifies magic and CRC, checks that key and dirty tails differ, and compares used segments against the configured GC threshold. For normal ksets, GC decodes each on-media key and drops the segment reference. It then advances and persists `key_tail`. For last-kset records, `last_kset_gc()` moves the key tail to the next segment and clears the old segment from `seg_map` if the dirty tail has left it. The work requeues itself after `PCACHE_CACHE_GC_INTERVAL` unless stopping or a fatal GC error occurs.

## Dependencies
The file depends on cache metadata helpers from `cache.h`, backing/cache-device headers, persistent memory safe copy (`copy_mc_to_kernel()`), bitmap weights, delayed workqueues, and pcache stop-state helpers from `dm_pcache.h`.

## Integration Points
`pcache_cache_start()` queues this work after cache initialization. `cache_key.c` writes the ksets consumed by GC, and writeback advances the dirty tail that gates GC progress. Segment reference counts and `seg_map` updates coordinate with segment allocation.

## Risks
A decode error increments `gc_errors` and stops future GC because partially advanced GC cannot be safely retried. Corrupt ksets cause GC to stop advancing without necessarily failing the target. Freeing a segment by clearing `seg_map` must only happen after dirty data has moved beyond it. Threshold calculation uses integer percent of `n_segs`, so small devices can have coarse behavior.

## Test/Build Signals
Runtime signals include periodic GC requeue, correct no-op when key and dirty tails match, key-tail advancement over normal ksets, segment transition over last-kset records, segment refcount drops, and `gc_errors` on decode corruption. Build requires the cache structures and helper prototypes from `cache.h`.
