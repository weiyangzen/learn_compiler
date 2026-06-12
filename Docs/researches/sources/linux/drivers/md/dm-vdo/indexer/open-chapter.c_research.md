# Research: sources/linux/drivers/md/dm-vdo/indexer/open-chapter.c

## Purpose

This file manages in-memory open chapters, the newest records not yet committed to volume storage. It implements per-zone hash tables for recent records, deletion marking, chapter close/collation into record and index pages, and save/load of open chapter records across clean shutdown.

## Important APIs/Data Structures

Public functions include `uds_make_open_chapter`, `uds_reset_open_chapter`, `uds_search_open_chapter`, `uds_put_open_chapter`, `uds_remove_from_open_chapter`, `uds_free_open_chapter`, `uds_close_open_chapter`, `uds_save_open_chapter`, `uds_load_open_chapter`, and `uds_compute_saved_open_chapter_size`. Important constants are `OPEN_CHAPTER_MAGIC`, `OPEN_CHAPTER_VERSION`, and `LOAD_RATIO`. Data structures are `open_chapter_zone` and `open_chapter_zone_slot`.

## Control Flow

Creation divides `records_per_chapter` by zone count for zone capacity and allocates a power-of-two hash slot table. `probe_chapter_slots` uses quadratic probing to find an existing live record or insertion slot. Put adds or updates a 1-based record array entry; remove marks a record-number-indexed slot as deleted. Chapter close interleaves zone records, fills unused/deleted entries with a valid fill record, builds a delta chapter index, and calls `uds_write_chapter`. Save writes magic, version, live record count, then interleaved live records. Load verifies magic/version, redistributes records to current zones by volume-index zone, and drops overflow records when a new zone would fill.

## Dependencies

It depends on geometry, chapter-index, volume write APIs, volume-index zone mapping through `index.h`, hash utilities, buffered I/O, VDO allocation/logging, and numeric/assert helpers.

## Integration Points

`index.c` owns per-zone open and writing chapters and invokes close when a zone fills. `index-layout.c` persists/restores open chapter data. Volume code stores the committed chapter pages. Chapter-index code builds the mapping from names to record pages.

## Risks

The fill-record logic assumes at least one zone closed at full capacity and its last record is valid. Deletions overlay hash slots by record number, which is compact but easy to misuse if slot/record indexing changes. Loading across different zone counts can discard newest records for overloaded zones. Chapter-index overflow logs warnings and can drop entries from the chapter index, reducing future dedupe hits.

## Test/Build Signals

Tests should cover insert/update/delete/search, full-zone closure, early closure with fill records, save/load round trips, changed zone-count load, corrupted magic/version, and chapter-index overflow behavior. Build signals include packed bitfield layout and calls into chapter-index/volume APIs.
