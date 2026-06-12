# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFCompileUnit.h

## Purpose
Declares `DWARFCompileUnit`, the compile-unit specialization of `DWARFUnit`. It adds compile-unit-specific address-range construction, dumping, skeleton resolution, and address lookup while preserving construction control through `DWARFUnit`.

## Important APIs/data structures
The public API includes `BuildAddressRangeTable`, `Dump`, `classof`, `GetNonSkeletonUnit`, and `LookupAddress`. The private constructor accepts `SymbolFileDWARF`, unit ID, LLVM unit header, abbreviation set, debug section, and DWO flag. Copying and assignment are disabled.

## Control flow
Clients treat the class polymorphically through `DWARFUnit` but can identify it with `classof` when `IsTypeUnit` is false. Construction is restricted to `DWARFUnit` through friendship, so parsed unit headers decide when a compile unit exists.

## Dependencies
The header depends on `DWARFUnit.h`, LLVM `Error`, and a forward declaration of `llvm::DWARFAbbreviationDeclarationSet`. It references `DWARFDebugAranges`, `DWARFDIE`, `DIERef::Section`, and DWARF address/offset types through included local definitions.

## Integration points
`DWARFDebugInfo` stores compile units in its unit collection and invokes compile-unit methods when building CU aranges or resolving DIE offsets. `SymbolFileDWARF` uses unit abstractions to map between DWARF compile units and LLDB compile units.

## Risks
Because construction is private and friend-based, changes to `DWARFUnit::extract` or unit-header parsing can break compile-unit creation. `LookupAddress` depends on function aranges being available and accurate.

## Test/build signals
Compile tests should cover LLVM RTTI-style `classof` and friend construction. Runtime tests should validate dump formatting, skeleton-to-non-skeleton conversion, and address lookup in compile units with and without address-range sections.
