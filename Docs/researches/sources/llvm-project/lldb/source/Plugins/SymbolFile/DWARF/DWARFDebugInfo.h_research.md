# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFDebugInfo.h

## Purpose
Declares `DWARFDebugInfo`, the high-level index over DWARF units and DIE offsets for a `SymbolFileDWARF`. It owns lazy unit-header parsing, compile-unit address ranges, type-unit hash lookup, skeleton/DWO matching state, and offset-to-DIE lookup APIs.

## Important APIs/data structures
Public APIs include `GetNumUnits`, `GetUnitAtIndex`, `GetUnitAtOffset`, `GetUnitContainingDIEOffset`, `GetSkeletonUnit`, `GetTypeUnitForHash`, `ContainsTypeUnits`, `GetDIE`, `GetCompileUnitAranges`, and `GetDwpSymbolFile`. It defines dump flags and a `Callback` typedef for DIE traversal-style callbacks. Important members are `m_dwarf`, `m_context`, `m_units_once_flag`, `m_units`, `m_cu_aranges_up`, `m_type_hash_to_unit_index`, and DWO skeleton maps.

## Control flow
The header presents an on-demand model: callers ask for units, type units, aranges, or DIEs; private methods parse the needed unit headers and use indexed lookup. Copy and assignment are disabled because the object owns caches tied to a specific symbol file and context.

## Dependencies
It depends on `DWARFDIE`, `DWARFTypeUnit`, `DWARFUnit`, `SymbolFileDWARF`, LLDB private declarations, LLVM `Error`, and standard map/vector types. It forward-declares `DWARFContext`.

## Integration points
`DWARFBaseDIE`, `DWARFDIE`, `DWARFAttribute`, `DWARFCompileUnit`, and parser code all rely indirectly on this unit/DIE indexing layer. `SymbolFileDWARF` uses it as the authoritative bridge between raw section offsets and unit/DIE handles.

## Risks
Because unit parsing is lazy, any API can trigger expensive section scans. Type-unit and skeleton maps must stay synchronized with `m_units`. The callback typedef exposes raw pointers and offsets, so callback users must respect unit and entry lifetimes.

## Test/build signals
Compile coverage should include all lookup APIs and dump flag constants. Behavioral tests should validate lazy parsing, section-aware offset ordering, type-unit detection, skeleton-unit lookup, and `GetDIE` resolution through non-skeleton units.
