# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/ManualDWARFIndex.h

## Purpose
`ManualDWARFIndex.h` declares the scan-based implementation of `DWARFIndex`. It builds lookup tables from DIEs and optionally skips units already covered by an accelerator index.

## Important APIs/data structures
`ManualDWARFIndex` derives from `DWARFIndex`. The constructor accepts a `Module`, `SymbolFileDWARF`, optional unit offsets to avoid, and optional type signatures to avoid. Public overrides implement all lookup categories and `Dump`. Private APIs handle indexing, cache encoding/decoding, cache key generation, unit indexing, and partial-index detection. State includes `SymbolFileDWARF *m_dwarf`, avoidance sets, `IndexSet<NameToDIE> m_set`, and `std::once_flag m_indexed_flag`.

## Control flow
`Preload` calls `Index`. Lookup methods also call `Index` before querying `m_set`. `IndexImpl` performs the actual scan once, while `IndexUnit` and `IndexUnitImpl` separate split-DWARF routing from per-DIE classification.

## Dependencies
The header depends on `DWARFIndex`, `ManualDWARFIndexSet`, `NameToDIE`, LLDB enums, and LLVM `DenseSet`. It forward declares `DWARFDebugInfo` and `SymbolFileDWARFDwo`.

## Integration points
This class is the baseline index used by `SymbolFileDWARF` and a fallback member inside `DebugNamesDWARFIndex`. It relies on `ManualDWARFIndexSet` for cache persistence and `NameToDIE` for each name map.

## Risks
Callers may construct a partial index with avoidance sets; cache and lookup behavior must preserve that distinction. The raw `m_dwarf` pointer assumes the symbol file outlives the index. All public lookups may trigger expensive indexing on first use.

## Test/build signals
Tests should instantiate full and partial manual indexes, verify one-time indexing, cache round trips, and lookup behavior across all maps.
