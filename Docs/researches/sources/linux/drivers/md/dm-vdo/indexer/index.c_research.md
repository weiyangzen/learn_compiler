# Research: sources/linux/drivers/md/dm-vdo/indexer/index.c

## Purpose

This file implements the core UDS index engine. It builds and tears down indexes, dispatches requests to zones, coordinates sparse-cache barriers, closes and writes chapters, loads clean saves, rebuilds after unclean shutdown, saves state, replaces storage, and reports aggregate index statistics.

## Important APIs/Data Structures

Public internal APIs are `uds_make_index`, `uds_free_index`, `uds_save_index`, `uds_replace_index_storage`, `uds_get_index_stats`, `uds_enqueue_request`, and `uds_wait_for_idle_index`. Key private structures include `chapter_writer`, zone messages, and the per-zone state from `struct index_zone`. Important constants include `NO_LAST_SAVE`. Request handling depends on request types and locations defined in `indexer.h`.

## Control Flow

Client requests enter from `index-session.c` and are enqueued to triage or directly to a zone. Triage checks whether sparse-cache membership should change and emits barrier messages when needed. Zone workers handle control messages or process POST/UPDATE/QUERY/QUERY_NO_UPDATE/DELETE. Lookup first consults the volume index, then the open/writing chapter, volume page cache, or sparse cache; mutating requests update volume index and open chapter. When a zone fills its open chapter it swaps buffers, announces closure, updates volume-index chapter windows, and the chapter writer commits after all zones submit. Load tries a clean state load first; permitted dirty loads rebuild by replaying on-disk chapters.

## Dependencies

It depends on `index-layout`, `open-chapter`, `volume`, `volume-index`, `sparse-cache`, funnel queues, hash utilities, VDO threading/allocation/logging, and the public API types in `indexer.h`.

## Integration Points

`index-session.c` owns lifecycle and callback dispatch around this engine. `index-layout.c` persists and restores state. `open-chapter.c` stores in-memory newest records and writes chapters. `volume-index.c` maps names to chapters. `sparse-cache.c` supports sparse chapter lookup. Volume APIs provide page cache, chapter read/write, prefetch, and chapter boundary discovery.

## Risks

Cross-zone coordination is subtle: zones must not get more than one chapter apart, the chapter writer waits for all zones, and sparse-cache barriers must rendezvous in every zone. Request requeue paths rely on saved location/virtual chapter still being valid. Rebuild can be interrupted by suspend and must leave state consistent. Overflow in volume or chapter indexes can intentionally drop records, which affects dedupe quality but not correctness. `need_to_save` is set on zone execution, so lifecycle code must drain workers before saving.

## Test/Build Signals

Important tests include multi-zone chapter closure, sparse multi-zone barrier ordering, single-zone sparse barrier simulation, clean load versus rebuild, suspend/resume during rebuild, delete/update collision handling, save after dirtying, and stats memory accounting. Build signals should cover flexible-array allocation, queue callback signatures, and all internal API prototypes.
