# Research: sources/linux/drivers/md/dm-vdo/indexer/geometry.c

## Purpose
`geometry.c` computes and manages the fixed layout parameters for a UDS index volume. It derives record, chapter, page, delta-list, address-bit, sparse, and remapped-chapter values from a small set of configuration inputs.

## Important APIs/Data Structures
- `uds_make_index_geometry()` allocates and fills `struct index_geometry` with base and derived fields.
- `uds_copy_index_geometry()` recreates an equivalent geometry.
- `uds_free_index_geometry()` releases it.
- `uds_map_to_physical_chapter()` maps virtual chapters to physical chapter slots, including reduced/remapped geometry.
- `uds_has_sparse_chapters()`, `uds_is_chapter_sparse()`, and `uds_chapters_to_expire()` answer sparse/expiration policy questions.

## Control Flow
Geometry creation computes records per page/chapter/volume, chapter delta-list count, payload bits, address bits, index pages per chapter via the delta-index page-count helper, pages per chapter/volume, and total bytes. Virtual-to-physical mapping uses simple modulo for non-reduced geometry, and a remapping-aware path when the index has been reduced by one chapter. Sparse checks compare the active virtual chapter window against dense capacity. Expiration returns zero before the index fills, adjusts for remapped physical chapters, and otherwise expires one chapter.

## Dependencies
The implementation depends on Linux compiler/log2 helpers and local errors, logging, allocation, assertions, delta-index sizing, and indexer record sizes.

## Integration Points
`config.c` creates geometry for new configurations and validates saved geometry. `chapter-index.c` uses geometry to size and hash chapter indexes. `hash-utils.h` uses geometry's address/list bit fields. Delta-index sizing feeds back into `index_pages_per_chapter`.

## Risks
- Many fields are derived and must remain internally consistent; callers should not mutate geometry after creation.
- Reduced-index detection is based on odd `chapters_per_volume`, so config generation must preserve that convention.
- Bit calculations such as `bits_per(record_pages_per_chapter - 1)` assume nonzero validated inputs.
- Sparse chapter policy depends on virtual chapter window arithmetic and can misclassify if oldest/newest values are inconsistent.

## Test/Build Signals
Tests should cover small/large memory geometries from config, sparse and dense layouts, reduced/remapped mapping edge cases, chapter expiration cases around remapped chapters, and derived size/page-count sanity. Build signals include successful linkage to `uds_get_delta_index_page_count()`.
