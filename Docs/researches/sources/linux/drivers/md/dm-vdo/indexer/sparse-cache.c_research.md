# Research: sources/linux/drivers/md/dm-vdo/indexer/sparse-cache.c

## Purpose

This file implements the sparse chapter index cache used when an index geometry has sparse chapters. It caches complete chapter indexes for sparse chapters so failed dense/open lookups can search older sparse records without loading every page repeatedly.

## Important APIs/Data Structures

Public APIs are `uds_make_sparse_cache`, `uds_free_sparse_cache`, `uds_sparse_cache_contains`, `uds_update_sparse_cache`, `uds_invalidate_sparse_cache`, and `uds_search_sparse_cache`. Private structures include `cached_index_counters`, `cached_chapter_index`, `search_list`, `threads_barrier`, and `sparse_cache`. Constants include `SKIP_SEARCH_THRESHOLD` and `ZONE_ZERO`.

## Control Flow

Allocation creates cache entries with page arrays, one cache-aligned search list per zone, scratch arrays, and two barriers. Normal membership checks are lockless per zone and update per-zone LRU order. Cache updates must be invoked by every zone with the same virtual chapter; threads rendezvous at `begin_update_barrier`, zone zero purges dead/skipped entries, loads the requested chapter index into the least-recent entry, copies its list to other zones, and all zones exit through `end_update_barrier`. Search walks the zone's LRU list, skips dead/expired/skipped entries, uses the index page map to choose a page, and records hits/misses in zone zero.

## Dependencies

It depends on geometry, chapter-index search, volume chapter-index loading, `index.h` zone state, `indexer.h`, dm-bufio buffers, semaphores, cache alignment, VDO allocation/logging/assert helpers, and the page map through `volume->index_page_map`.

## Integration Points

`index.c` decides when to send sparse-cache barrier messages and calls `uds_update_sparse_cache` from zone workers. `index.c` also calls `uds_search_sparse_cache` after volume-index misses or sparse hits. `volume` supplies cached chapter index pages and record pages. `volume-index.c` supplies hook sampling and virtual chapter hints.

## Risks

Correctness relies on the invariant that cache membership does not change between coordinated updates and that every zone reaches each barrier exactly once. If a zone misses a barrier, all participating threads can block. `down_interruptible` is retried with `fsleep`, so signals do not abort waits. Search skip heuristics must not affect membership answers. Zone-local LRU lists are copied only during updates, so out-of-band mutation would violate assumptions.

## Test/Build Signals

Tests should cover multi-zone barrier updates, single-zone bypass behavior from `index.c`, searching a specific chapter versus whole cache, eviction/LRU order, expired chapter purge, skip threshold behavior, invalidation releasing dm-bufio buffers, and concurrent request stress. Build signals include semaphore API use, cache-aligned flexible allocations, and chapter-index page search signatures.
