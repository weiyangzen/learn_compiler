# Research: sources/linux/drivers/md/dm-vdo/indexer/chapter-index.c

## Purpose
`chapter-index.c` implements open and closed chapter index operations on top of the delta index. It records record-name-to-record-page mappings for the current mutable chapter, packs them into immutable chapter index pages, validates pages during rebuild, and searches pages for candidate record locations.

## Important APIs/Data Structures
- `struct open_chapter_index` owns geometry, a mutable `delta_index`, virtual chapter number, volume nonce, and memory size.
- `uds_make_open_chapter_index()` allocates the open index and initializes a one-zone delta index sized from geometry.
- `uds_put_open_chapter_index_record()` hashes a record name to a delta list/address and inserts a page-number payload.
- `uds_pack_open_chapter_index_page()` packs ranges of delta lists to a page, removing entries if a page would overflow.
- `uds_initialize_chapter_index_page()`, `uds_validate_chapter_index_page()`, and `uds_search_chapter_index_page()` operate on immutable page-backed delta indexes.

## Control Flow
Creation builds the mutable delta index with one extra page of memory for rebalancing. Emptying resets the delta index and assigns a new virtual chapter. Insert hashes the record name, searches the target delta list, checks duplicate collision state, and inserts either a normal or collision entry. Packing repeatedly calls `uds_pack_delta_index_page()`; when lists do not fit, it logs stats and removes entries from a selected list until packing succeeds. Validation iterates every list and every entry on an immutable page, checking decode correctness and payload range. Search hashes the name, adjusts for the page's list range, and returns either the stored record page or `NO_CHAPTER_INDEX_ENTRY`.

## Dependencies
The implementation depends on UDS errors, logging, allocation, assertions, hash utilities, geometry, delta-index APIs, and record-name definitions from `indexer.h`.

## Integration Points
Open chapters use this file while accepting new records. Closed/cached chapter pages use `delta_index_page` initialization/search from this file. Geometry values determine hash partitioning, payload width, page size, and record-page bounds.

## Risks
- Packing may drop chapter-index entries to fit pages, reducing lookup precision and requiring later record-page verification to avoid false negatives.
- Collision handling assumes duplicate full names are invalid except for specific rebuild paths handled elsewhere.
- Validation intentionally treats unwritten/random pages as `UDS_CORRUPT_DATA` without noisy logging, so callers must distinguish expected rebuild gaps from fatal corruption.

## Test/Build Signals
Tests should insert/search normal and colliding names, reset for a new chapter, pack across multiple pages, force overflow removal paths, validate corrupt pages, and verify page-number bounds. Build signals include consistent use of geometry-derived delta list and payload parameters.
