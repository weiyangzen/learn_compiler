# Research: sources/linux/drivers/md/dm-vdo/indexer/volume.h

## Purpose
`volume.h` declares the UDS volume abstraction used to store, cache, search, write, and rebuild persistent dedupe index chapters. It exposes the page-cache-facing data structures used by `volume.c` and the public API consumed by the wider indexer.

## Important APIs and Data Structures
- `enum index_lookup_mode` switches normal lookup validation from the relaxed rebuild mode used while scanning stored chapters.
- `struct queued_read` records one pending physical page read and the linked list of `uds_request` objects waiting for it.
- `struct search_pending_counter` is cache-line aligned to reduce false sharing across index zones.
- `struct cached_page` combines a dm-bufio `buffer`, parsed `delta_index_page`, physical page number, LRU timestamp, and read-pending marker.
- `struct page_cache` owns cache slots, physical-page-to-slot index, pending search counters, circular read queue state, and LRU clock.
- `struct volume` ties geometry, dm-bufio client, sparse cache, page cache, index page map, reader threads, radix sorter, and storage nonce into one object.

## Control Flow
- Callers construct a volume with `uds_make_volume()` and release it with `uds_free_volume()`.
- Searches use `uds_search_volume_page_cache()` for normal requests or `uds_search_volume_page_cache_for_rebuild()` for rebuild scanning.
- Direct page readers use `uds_get_volume_record_page()`, `uds_get_volume_index_page()`, or `uds_read_chapter_index_from_volume()`.
- Writers call `uds_write_chapter()` after an open chapter has been prepared, then `uds_forget_chapter()` can invalidate overwritten chapter pages.
- Storage migration or reopen flows use `uds_replace_volume_storage()` to point the volume at a different block device/layout.

## Dependencies
- Linux dependencies include atomics, cache alignment constants, dm-bufio buffers, and limits.
- UDS dependencies include `chapter-index`, `geometry`, `indexer`, `index-layout`, `index-page-map`, `radix-sort`, and `sparse-cache`.
- Shared utilities include `permassert` and `thread-utils`.

## Integration Points
- `struct volume` is part of the UDS index implementation and is driven by configuration from `uds_configuration` and layout from `index_layout`.
- The request API uses `uds_request`, record names, and record metadata definitions from indexer headers.
- Reader thread synchronization fields are intentionally exposed in the struct because `volume.c` operates directly on them.

## Risks
- The header exposes implementation-heavy structs rather than opaque handles, so any field layout change can ripple to in-tree users.
- `VOLUME_CACHE_QUEUED_FLAG` logic in the implementation depends on `page_cache.index` entries being `u16`.
- `search_pending_counter` is manually aligned; changing it can hurt cache-line isolation and concurrency behavior.

## Test/Build Signals
- Compile-time signals come from users needing complete type declarations for `struct volume`, `struct page_cache`, and related fields.
- Integration tests should exercise API pairs: make/free, write/search, forget/search miss, replace storage, rebuild search, and direct page fetch.
