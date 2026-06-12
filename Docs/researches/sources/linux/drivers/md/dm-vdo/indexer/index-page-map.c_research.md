# Research: sources/linux/drivers/md/dm-vdo/indexer/index-page-map.c

## Purpose

This file implements the index page map, a compact table mapping each physical chapter and index page to the highest delta-list number contained on that page. The map lets volume lookups read only the index page needed for a record name instead of scanning all index pages in a chapter.

## Important APIs/Data Structures

The concrete `struct index_page_map` is declared in the header and stores geometry, `last_update`, `entries_per_chapter`, and a `u16` entries array. Public functions allocate/free the map, update it during chapter writes or rebuild, find an index page for a name, compute list-number bounds, compute serialized size, and read/write the persistent format. The file-level format is `"ALBIPM02"`, followed by `last_update` and little-endian `u16` entries.

## Control Flow

`uds_make_index_page_map` sizes the entries to `chapters_per_volume * (index_pages_per_chapter - 1)`, omitting the final page because its upper bound is the chapter's final delta list. `uds_update_index_page_map` records the highest list for non-final pages and updates `last_update`. Lookup hashes the record name to a chapter delta-list number, scans the per-chapter upper bounds, and returns the first page whose bound covers the list. Save/load use a temporary contiguous buffer, verify magic on load, and flush the writer on save.

## Dependencies

It depends on geometry, hash utilities, buffered I/O from `io-factory`, endian string helpers, VDO allocation/logging, and UDS error values. The hash path uses `uds_hash_to_chapter_delta_list`.

## Integration Points

`index-layout.c` persists the map in save regions. `index.c` rebuilds it when replaying chapters and updates it when reading on-disk chapter index pages. `sparse-cache.c` consults it to choose the cached chapter index page to search.

## Risks

The map assumes monotonic delta-list ranges across index pages. A corrupt or stale entry can direct searches to the wrong page, causing false negatives or unnecessary rebuild. Serialization stores entries as `u16`; geometry must ensure highest delta-list values fit. There is no checksum beyond magic and size discipline inherited from the region.

## Test/Build Signals

Useful tests include round-trip serialization, lookup boundary cases for first/middle/final pages, rebuild from known chapter pages, magic corruption, and geometry configurations with one or many index pages per chapter.
