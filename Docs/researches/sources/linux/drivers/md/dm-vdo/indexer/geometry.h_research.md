# Research: sources/linux/drivers/md/dm-vdo/indexer/geometry.h

## Purpose
`geometry.h` declares the UDS index volume geometry structure, layout constants, creation/copy/free APIs, virtual-to-physical chapter mapping, and sparse/expiration helpers.

## Important APIs/Data Structures
- `struct index_geometry` stores base fields such as bytes per page, record pages per chapter, chapter counts, remapping fields, and derived fields such as pages per volume, records per chapter, delta lists, address bits, payload bits, and dense chapters.
- Constants define record size, default page size, records per page, default/small record pages per chapter, chapters per volume, default sparse count, default mean-delta bits, default delta-list bits, and header pages.
- Inline helpers identify reduced and sparse geometries.
- Public APIs are creation/copy/free, physical mapping, sparse checks, and expiration count.

## Control Flow
The header's inline helpers are simple predicates. The declared functions support the broader flow where configuration creates geometry, index code uses it for addressing and sizing, and chapter lifecycle code maps and expires virtual chapters.

## Dependencies
It includes `indexer.h` for record-name/data sizes and common UDS types.

## Integration Points
Geometry is referenced by configuration, hash utilities, chapter indexes, delta-index sizing, and volume layout management. It is the shared contract for interpreting chapter/page/record addresses.

## Risks
- Default constants influence persistent layout; changing them changes index format and compatibility.
- `uds_is_reduced_index_geometry()` uses a compact convention rather than an explicit field.
- `bytes_per_volume` is a `size_t`, so very large geometry inputs need validation before creation.

## Test/Build Signals
Build signals include compile-time availability of UDS record size constants. Tests should verify derived fields through `uds_make_index_geometry()` rather than constructing this struct manually.
