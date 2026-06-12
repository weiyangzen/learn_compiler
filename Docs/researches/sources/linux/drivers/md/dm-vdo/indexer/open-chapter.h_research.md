# Research: sources/linux/drivers/md/dm-vdo/indexer/open-chapter.h

## Purpose

This header defines the open-chapter zone data structures and operations. It exposes the in-memory staging area for records before they become an on-disk chapter.

## Important APIs/Data Structures

`OPEN_CHAPTER_RECORD_NUMBER_BITS` caps record numbers stored in hash slots. `struct open_chapter_zone_slot` stores a record number and deleted flag in a packed bitfield. `struct open_chapter_zone` stores capacity, current size, deletion count, record array, slot count, and flexible slot table. APIs cover allocation, reset, search, put, remove, free, close/write chapter, save/load, and saved-size calculation.

## Control Flow

Index code creates two open chapters per zone, one active and one writing. Records are inserted, searched, or marked deleted until the zone fills. Closing collates all zones through `uds_close_open_chapter`. Clean save/load serializes only live records and rebuilds per-zone open chapter state.

## Dependencies

It includes `chapter-index.h`, `geometry.h`, `index.h`, and `volume.h`. That gives it direct access to geometry, per-index/per-zone state, chapter index construction, and volume writing.

## Integration Points

`index.c` uses this header for zone request processing and chapter writer operation. `index-layout.c` uses the save/load APIs when persisting state. `volume-index.c` indirectly determines zones used during open-chapter load through `index->volume_index`.

## Risks

The header couples open chapter code tightly to `struct uds_index`, creating broad recompilation impact. The packed slot bitfield must be large enough for maximum zone capacity. Callers must not use deleted records as live search hits.

## Test/Build Signals

Build signals should catch bitfield capacity/type issues and circular include compatibility. Runtime signals should validate zone capacity calculations, close/save/load flows, and delete semantics.
