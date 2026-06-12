# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFCompileUnit.cpp

## Purpose
Implements compile-unit-specific behavior for DWARF units. The main responsibility is building accurate compile-unit address ranges when `.debug_aranges` is absent, incomplete, or untrusted, and offering address lookup into function aranges.

## Important APIs/data structures
Implemented methods are `Dump`, `BuildAddressRangeTable`, `GetNonSkeletonUnit`, and `LookupAddress`. It operates on `DWARFDebugAranges`, `DWARFDebugInfoEntry`, LLVM `DWARFAddressRange`, LLDB `CompileUnit`, `LineTable`, `SymbolContext`, and optional debug-map support.

## Control flow
`BuildAddressRangeTable` first reads ranges from the compile-unit DIE using `GetAttributeAddressRanges`. If that yields no new ranges, it tries Darwin debug-map OSO ranges when the compile unit has no extra compile-unit split. If still empty, it falls back to line-table contiguous file address ranges. `LookupAddress` obtains function aranges and maps an address to the DIE offset stored in the range table.

## Dependencies
The file depends on `DWARFCompileUnit.h`, `DWARFDebugAranges`, DWARF logging, `SymbolFileDWARFDebugMap`, LLDB compile-unit and line-table classes, stream formatting, and LLVM DWARF address ranges.

## Integration points
`DWARFDebugInfo::GetCompileUnitAranges` calls each unit's `BuildAddressRangeTable` when object-file address ranges cannot be trusted. `LookupAddress` is a local unit-level address-to-DIE helper used after function aranges have been built by the broader DWARF unit machinery.

## Risks
The method has multiple fallback paths with different trust levels. Incorrect producer ranges, missing line tables, debug-map compile-unit mismatches, or untrusted object-file range policy can affect address lookup quality. Errors from range extraction are logged and then fallback logic continues.

## Test/build signals
Tests should cover units with explicit CU ranges, no `.debug_aranges`, debug-map OSO ranges, line-table-only debug info, and empty/untrusted range data. Build signals require LLDB symbol and line-table APIs plus LLVM address-range support.
