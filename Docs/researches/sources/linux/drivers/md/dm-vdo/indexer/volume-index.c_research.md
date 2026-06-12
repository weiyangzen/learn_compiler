# Research: sources/linux/drivers/md/dm-vdo/indexer/volume-index.c

## Purpose

This file implements the UDS volume index, the top-level name-to-chapter hint index. It maps record names to virtual chapters using delta indexes split by zones and, for sparse geometries, split again into sampled hook and non-hook subindexes.

## Important APIs/Data Structures

Public APIs include construction/free, save-block computation, zone selection, sample detection, lookup for sparse cache, record get/put/remove/chapter-update, open-chapter window updates, save/load, and stats. Private structures include `sub_index_parameters`, `split_config`, `chapter_range`, `sub_index_data` (`MI5-0005`), and `volume_index_data` (`MI6-0001`). Header structures include `volume_sub_index`, `volume_sub_index_zone`, `volume_index_zone`, `volume_index`, and `volume_index_record`.

## Control Flow

Initialization computes delta-list count, address bits, chapter bits, memory sizing, lazy flush targets, and per-zone state, then creates one or two delta indexes. For sparse geometries, configuration is split so sampled hooks cover all chapters and non-hooks cover only dense chapters. Record lookup hashes the name to an address and delta list, lazily flushes invalid chapters if needed, and returns a `volume_index_record` positioned for subsequent insert/update/remove. Mutations use that record to insert a chapter value, remove the entry, or update its chapter. Open-chapter updates advance each zone's valid virtual chapter window and may early-expire chapters if zone memory exceeds its target. Save/load serializes a wrapper for sparse format, per-zone subindex headers, flush chapter arrays, delta index data, and guard lists.

## Dependencies

It depends on delta-index APIs, geometry/config helpers, hash utilities for extracting address/list/sample bits, buffered I/O, VDO allocation/logging/assert helpers, kernel mutex/cache/log2/bit helpers, and public UDS record types.

## Integration Points

`index.c` uses volume-index records for every request, sparse-cache triage via sampled hook lookups, zone routing, and chapter-window advancement. `index-layout.c` saves/loads volume-index zones in save regions. `open-chapter.c` uses zone selection when redistributing saved records. Sparse cache membership decisions depend on `uds_lookup_volume_index_name` and `uds_is_volume_index_sample`.

## Risks

The volume index is a hint index: non-collision entries can point to a chapter that must still be searched for an exact name. Lazy invalidation means lookup is mutating and must be protected for hook subindexes where sparse-cache lookup can race. Chapter-number conversion uses masked rolling values, so virtual range bounds must be correct. Early flushes and overflow intentionally drop entries, reducing dedupe effectiveness. Save/load consistency depends on matching per-zone nonce, sparse sample rate, chapter ranges, flush arrays, and delta-index guard lists.

## Test/Build Signals

Tests should cover dense and sparse initialization, sample routing, zone mapping stability, record put/get/update/remove, collision handling, lazy flush of expired chapters, early flush under memory pressure, sparse hook locking, save/load round trips, corrupt magic/nonce/sample-rate/range handling, and stats aggregation. Build signals include delta-index API compatibility and cache-aligned zone allocation.
