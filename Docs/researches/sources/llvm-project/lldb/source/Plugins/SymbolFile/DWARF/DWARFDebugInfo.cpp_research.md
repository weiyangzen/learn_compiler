# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFDebugInfo.cpp

## Purpose
Implements `DWARFDebugInfo`, the manager for DWARF unit headers, unit lookup, type-unit hash lookup, skeleton/DWO matching, compile-unit aranges, and DIE lookup by section/offset.

## Important APIs/data structures
Implemented APIs include the constructor, `GetCompileUnitAranges`, `ParseUnitsFor`, `GetSkeletonUnit`, `ParseUnitHeadersIfNeeded`, `GetNumUnits`, `GetUnitAtIndex`, `FindUnitIndex`, `GetUnitAtOffset`, `GetUnitContainingDIEOffset`, `GetDwpSymbolFile`, `GetTypeUnitForHash`, `ContainsTypeUnits`, and `GetDIE`. Key state includes `m_units`, `m_cu_aranges_up`, `m_type_hash_to_unit_index`, and DWO-ID-to-skeleton-unit maps for DWARF4 and DWARF5.

## Control flow
Unit headers are parsed lazily through `ParseUnitHeadersIfNeeded`, which calls `ParseUnitsFor` on `.debug_info` and `.debug_types` once and sorts type hashes. `ParseUnitsFor` repeatedly calls `DWARFUnit::extract`, records skeleton DWO IDs, appends units, and indexes type-unit hashes. Unit lookup uses upper-bound search by `(section, offset)` and then validates exact or containing offsets. `GetCompileUnitAranges` parses `.debug_aranges`, supplements missing CUs when object-file ranges are untrusted, sorts the result, and caches it.

## Dependencies
The file depends on `SymbolFileDWARF`, `DWARFContext`, `DWARFCompileUnit`, `DWARFDebugAranges`, `DWARFDebugInfoEntry`, `DWARFFormValue`, `DWARFTypeUnit`, `SymbolFileDWARFDwo`, DWARF logging, LLDB object-file APIs, and LLVM casting/sorting/search helpers.

## Integration points
`SymbolFileDWARF` owns or uses `DWARFDebugInfo` to access units and DIEs. `DWARFContext` supplies section bytes. `DWARFCompileUnit::BuildAddressRangeTable` is called to repair incomplete arange data. DWO and DWP symbol file support uses skeleton-unit lookup to connect split units back to main units.

## Risks
Lazy parsing must be thread-safe and uses `once_flag`, but all downstream unit data must remain stable after parsing. `FindUnitIndex` assumes `m_units` is sorted by section and offset as parsed. Skeleton lookup for DWARF4 is more expensive because it may parse unit DIEs to find DWO IDs. Bad unit headers stop parsing of the current section.

## Test/build signals
Tests should cover mixed `.debug_info`/`.debug_types` parsing, malformed unit header logging, type-unit hash lookup, exact and containing unit-offset lookup, DWO skeleton matching for DWARF4 and DWARF5, and arange supplementation when `ObjectFile::CanTrustAddressRanges` is false.
