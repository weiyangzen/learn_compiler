# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFUnit.h

## Purpose
`DWARFUnit.h` declares the shared base class for DWARF compile units and type units. It is the owner of unit header metadata, DIE storage, split-DWARF links, base offsets, range/list tables, and unit-level services used by parsing, lookup, and expression evaluation.

## Important APIs/data structures
`DWARFUnit` derives from `DWARFExpression::Delegate` and `UserID`. It declares static `extract`, lazy extraction methods, `ScopedExtractDIEs`, DIE accessors, form/header accessors, range/list APIs, location-list parsing, split-DWARF APIs, producer/language/path metadata, and `BuildAddressRangeTable` as a subclass hook. Important state includes `m_dwarf`, `m_dwo`, `m_header`, `m_abbrevs`, `m_die_array`, `m_first_die`, mutexes, base offsets, producer caches, line-table offset, range/list table caches, section kind, and DWO error state.

## Control flow
Callers usually enter through `extract` to create a concrete unit. Later operations call `ExtractUnitDIEIfNeeded` for cheap unit metadata or `ExtractDIEsIfNeeded` for full DIE traversal. `ExtractDIEsScoped` allows temporary full extraction and cleanup unless another caller permanently extracted the unit. `GetNonSkeletonUnit` transparently redirects skeleton units to DWO units when available.

## Dependencies
The header depends on `DWARFDIE`, `DWARFDebugInfoEntry`, `DWARFExpression`, `XcodeSDK`, LLDB enums, LLVM DWARF address ranges, abbreviations, range-list tables, and LLVM mutex primitives.

## Integration points
`DWARFCompileUnit` and `DWARFTypeUnit` subclass this type. `DWARFFormValue`, `DWARFDebugInfoEntry`, indexes, `SymbolFileDWARF`, location expressions, and split-DWARF symbol files all call into it.

## Risks
Several accessors can trigger parsing, DWO loading, or error reporting. Stored DIE pointers are valid only while `m_die_array` remains populated. Skeleton-vs-non-skeleton behavior is subtle and explicitly documented for lookup APIs. Unit-dependent form interpretation requires base offsets to be extracted before use.

## Test/build signals
Tests should stress concurrent/lazy extraction, scoped cleanup, unit header variants, DWO and DWP linking, base attribute extraction, range/list offset lookup, and expression delegate hooks.
