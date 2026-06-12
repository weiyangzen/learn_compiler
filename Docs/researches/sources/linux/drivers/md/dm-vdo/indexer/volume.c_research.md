# Research: sources/linux/drivers/md/dm-vdo/indexer/volume.c

## Purpose
`volume.c` implements the UDS/VDO index volume storage manager. It maps virtual and physical chapters to dm-bufio pages, reads and writes chapter index pages and record pages, maintains an in-memory page cache, services asynchronous page reads for index-zone requests, invalidates overwritten chapters, and discovers valid chapter boundaries during rebuild.

## Important APIs and Data Structures
- Public entry points include `uds_make_volume()`, `uds_free_volume()`, `uds_replace_volume_storage()`, `uds_write_chapter()`, `uds_find_volume_chapter_boundaries()`, `uds_search_volume_page_cache()`, `uds_search_volume_page_cache_for_rebuild()`, `uds_search_cached_record_page()`, `uds_forget_chapter()`, `uds_prefetch_volume_chapter()`, `uds_read_chapter_index_from_volume()`, `uds_get_volume_record_page()`, and `uds_get_volume_index_page()`.
- `union invalidate_counter` packs a physical page and sequence counter into an atomically read/written 64-bit value. Odd counters mean a zone thread is currently searching that page.
- `page_cache` fields from `volume.h` are operated here: `index`, `cache`, `read_queue`, LRU `clock`, and per-zone `search_pending_counters`.
- `cached_page` holds a dm-bufio buffer, physical page identity, LRU timestamp, read-pending state, and parsed `delta_index_page`.
- `queued_read` groups all `uds_request` objects waiting on the same physical page.

## Control Flow
- Page address helpers translate between chapter/page coordinates and physical page numbers, with one header page reserved at the start of the volume.
- Fast lookup begins with `search_cached_index_page()` or `uds_search_cached_record_page()`. A zone calls `begin_pending_search()`, checks the cache, and either searches the cached page or drops into the read queue path.
- If a page is absent, `get_volume_page_protected()` releases the pending-search counter, takes `read_threads_mutex`, repeats the cache lookup, and either enqueues the request or protects a page that arrived meanwhile.
- Reader threads run `read_thread_function()`: reserve a queue entry, choose an LRU victim with `select_victim_in_cache()`, read via `dm_bufio_read()`, parse index pages, install the page with a write barrier, immediately search it for queued requests, and requeue requests to `STAGE_INDEX`.
- Writes go through `uds_write_chapter()`: pack/donate index pages first, encode sorted record pages as heap-ordered binary search trees, mark dm-bufio buffers dirty, and flush dirty buffers.
- Rebuild probing uses `probe_chapter()`, `find_real_end_of_volume()`, and `find_chapter_limits()` to locate contiguous valid virtual chapter ranges while tolerating a bounded run of bad chapters.

## Dependencies
- Kernel primitives: `dm-bufio`, atomics, mutexes, memory barriers, `cond_resched()`, and error-pointer handling.
- UDS index components: `chapter-index`, `geometry`, `index-layout`, `index-page-map`, `radix-sort`, `sparse-cache`, `hash-utils`, and `indexer` request staging.
- Shared VDO utilities: `memory-alloc`, `logger`, `permassert`, `thread-utils`, and `string-utils`.

## Integration Points
- Volume search is part of the UDS dedupe request pipeline; queued requests are re-enqueued through `uds_enqueue_request(request, STAGE_INDEX)`.
- Chapter writes update `index_page_map` so later lookups can identify the single chapter index page needed for a record name.
- The page cache coexists with dm-bufio caching, but dm-bufio buffers are still explicitly released or donated to cache entries.
- `uds_replace_volume_storage()` is used when an index layout switches backing storage; it invalidates cached state before opening a new dm-bufio client.

## Risks
- Cache correctness relies on paired memory barriers around invalidate counters and cache index publication. Any future change to `begin_pending_search()`, `end_pending_search()`, `put_page_in_cache()`, or `get_page_and_index()` is high risk.
- Read queue indexes encode a queued flag in the high bit, so queue size and cache-slot limits must stay below the defined bit partition.
- `find_chapter_limits()` assumes at most one contiguous bad-chapter region from unflushed writes; more complex corruption may produce `UDS_CORRUPT_DATA` or misleading boundaries.
- Reader-thread cancellation and invalidation rely on `entry->invalid` and queue index state; races around invalidated pages are subtle.

## Test/Build Signals
- Build coverage requires the dm-vdo indexer objects and Linux headers providing `dm_bufio_*`, atomics, and bio infrastructure.
- Runtime signals include corrupt index-page warnings, page-map mismatch logs, read queue full debug logs, and chapter boundary errors.
- Useful behavioral tests include cache hit/miss lookup, duplicate queued readers for one page, chapter overwrite invalidation, chapter write/readback, storage replacement, sparse index operation, and rebuild boundary discovery with bad chapter gaps.
