# Research: sources/linux/drivers/md/dm-vdo/indexer/volume-index.h

## Purpose

This header defines the volume index interface and data structures. The volume index maps a record name to a chapter hint and can store collision records when the shortened key is ambiguous.

## Important APIs/Data Structures

`NO_CHAPTER` is the sentinel for no virtual chapter. `struct volume_index_stats` reports delta-index and eviction/overflow counters. `struct volume_sub_index_zone` tracks each zone's valid chapter window and early flushes. `struct volume_sub_index` stores a delta index plus flush state, chapter masks, list counts, zone counts, and sizing. `struct volume_index` combines sparse sample rate, zone count, memory size, non-hook/hook subindexes, and per-zone hook mutexes. `struct volume_index_record` is the positioned handle for get/put/remove/update operations.

## Control Flow

Callers create a volume index from configuration and volume nonce, route each request to a zone with `uds_get_volume_index_zone`, fetch a record handle with `uds_get_volume_index_record`, then mutate it or inspect its chapter. Chapter close/rebuild paths update open chapter windows. Save/load functions serialize and restore all zones. Stats are collected from underlying delta indexes.

## Dependencies

It includes Linux limits, thread utilities, `config.h`, `delta-index.h`, and `indexer.h`. It therefore exposes delta-index entry details inside `volume_index_record`.

## Integration Points

`index.c` is the primary runtime user. `index-layout.c` persists the object. `open-chapter.c` needs zone selection during load. `sparse-cache.c` and triage logic use sample detection and hook lookup to manage sparse chapters.

## Risks

`volume_index_record` is stateful and only valid after `uds_get_volume_index_record`; using mutation APIs on an uninitialized or already removed record returns errors or corrupts position. Hook records may carry a mutex pointer that mutation functions must respect. Chapter windows and masks must remain synchronized with geometry and save/load format.

## Test/Build Signals

Build coverage should validate `delta_index_entry` embedding and all prototypes. Runtime tests should include record-handle lifecycle, sparse versus dense routing, chapter-window advancement, save/load, and stats fields.
