# Research: sources/linux/drivers/md/dm-vdo/indexer/index-page-map.h

## Purpose

This header defines the index page map interface. It describes the map as the structure that records how chapter delta lists are distributed among index pages so volume lookups can avoid reading unnecessary pages.

## Important APIs/Data Structures

`struct index_page_map` contains a geometry pointer, the virtual chapter number of the last update, `entries_per_chapter`, and a dynamically allocated `u16 *entries` table. APIs include construction/destruction, persistent read/write, incremental update, page-number lookup by record name, list-bound lookup for a page, and saved-size calculation.

## Control Flow

Users create the map from an `index_geometry`, fill or update it as chapters are written/replayed, query it before reading chapter index pages, and serialize it as part of index save. `uds_get_list_number_bounds` reverses the map entry meaning to provide the inclusive delta-list range represented by a page.

## Dependencies

The header depends on `geometry.h` for chapter/page counts and on `io-factory.h` for buffered readers/writers. It also refers to public record names from the wider UDS API through included geometry/io dependencies.

## Integration Points

`volume` and `sparse-cache` search paths use `uds_find_index_page_number`. `index-layout.c` persists this object. `index.c` rebuilds and updates it during recovery. Chapter writing code must produce page bounds compatible with this map.

## Risks

The structure stores a borrowed geometry pointer, so geometry lifetime must exceed map lifetime. Since the final page is implicit, callers must pass valid page numbers and respect `entries_per_chapter`. Incorrect update order can leave `last_update` newer than fully populated entries.

## Test/Build Signals

Build signals are primarily signature compatibility across layout, volume, and sparse cache users. Runtime signals should verify page lookup, list bounds, final-page behavior, and save-size consistency with the binary format.
