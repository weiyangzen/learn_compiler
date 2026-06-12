# Research: sources/linux/drivers/md/dm-vdo/indexer/chapter-index.h

## Purpose
`chapter-index.h` declares the chapter-index interface and the mutable open-chapter index structure used by the UDS indexer.

## Important APIs/Data Structures
- `NO_CHAPTER_INDEX_ENTRY` is the sentinel returned when a page search finds no candidate.
- `struct open_chapter_index` combines geometry, a mutable delta index, current virtual chapter, volume nonce, and memory accounting.
- APIs cover open-index allocation/free/reset, record insertion, page packing, immutable page initialization, validation, and search.

## Control Flow
Callers create an open chapter index, empty it for each new virtual chapter, add records as the chapter fills, pack sections to immutable pages when closing/persisting, and initialize/search/validate immutable pages when reading closed chapters.

## Dependencies
It includes `delta-index.h` and `geometry.h`, so callers get the delta-index page type and geometry-derived hash/layout parameters.

## Integration Points
This header is the bridge between higher-level chapter lifecycle code and the lower-level delta-index bitstream implementation. Record names come from `indexer.h` through included dependencies, and page buffers are passed to delta-index page initialization.

## Risks
- The sentinel is `U16_MAX`; geometry must ensure valid record pages never use that value.
- `open_chapter_index` exposes its delta index, but callers should use the chapter-index functions to preserve hashing and collision semantics.
- Memory sizing depends on geometry and must match the persistent page layout.

## Test/Build Signals
Build checks should verify that all APIs marked `__must_check` propagate errors. Behavioral tests should cover open and immutable chapter paths using the same geometry.
