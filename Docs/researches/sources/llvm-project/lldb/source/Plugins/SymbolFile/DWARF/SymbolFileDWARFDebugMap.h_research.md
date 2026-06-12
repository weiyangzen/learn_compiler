# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/SymbolFileDWARFDebugMap.h

## Purpose
`SymbolFileDWARFDebugMap.h` declares the `dwarf-debugmap` symbol-file plugin used by LLDB to present linked executable debug information that is physically stored in separate OSO object files. It acts as a dispatching and address-linking layer between the main executable symbol table/debug map and per-object-file `SymbolFileDWARF` instances.

## Important APIs/data structures
The central class is `lldb_private::plugin::dwarf::SymbolFileDWARFDebugMap`, derived from `SymbolFileCommon`. It implements the broad `SymbolFile` surface for compile units, languages, functions, line tables, macros, support files, types, imports, blocks, variables, symbol context lookup, global/function/type lookup, namespaces, call edges, Clang AST dumping, separate debug info reporting, statistics, compile options, and function call labels.

`CompileUnitInfo` stores one debug-map object-file entry: executable file spec, OSO path and modification time, load error, shared `OSOInfo`, compile-unit smart pointers, compile-unit ID-to-index map, executable symbol-index/id ranges, and a `FileRangeMap` mapping object-file ranges to executable ranges. `OSOInfo` wraps the loaded object module. `OSOEntry` records executable symbol index and OSO file address inside the `DebugMap`.

The class maintains `m_compile_unit_infos`, sorted function/global symbol indexes, an OSO cache keyed by path and timestamp, forward-declaration DIE/type maps, `UniqueDWARFASTTypeMap`, DIE-to-type cache, and the main `DebugMap`.

## Control flow
Plugin lifecycle starts through `Initialize`, `Terminate`, `CreateInstance`, `CalculateAbilities`, and `InitializeObject`. `InitOSO` discovers and initializes OSO modules from the executable debug map. `CalculateNumCompileUnits` reports object-file count rather than the true compile-unit count, and `ParseCompileUnitAtIndex` returns the first compile unit for an object file.

Most parse and lookup overrides find the relevant `CompileUnitInfo`, locate the corresponding OSO module/object/symbol file through helpers like `GetSymbolFile`, `GetSymbolFileByOSOIndex`, or `GetModuleByCompUnitInfo`, then forward work to the underlying DWARF symbol file. Address-sensitive flows call `AddOSOFileRange`, `FinalizeOSOFileRanges`, `LinkOSOAddress`, `LinkOSOFileAddress`, or `LinkOSOLineTable` to translate `.o` file addresses into linked executable addresses.

## Dependencies
The header depends on LLDB symbol-file interfaces, modules, object files, compile units, symbols, line tables, variables, Clang compiler contexts, `RangeMap`, `StructuredData`, DWARF classes (`DIERef`, `DWARFCompileUnit`, `DWARFDebugAranges`, `DWARFDeclContext`, `DWARFDIE` through friends), and `UniqueDWARFASTType`.

## Integration points
This plugin integrates with LLDB's plugin manager under the static name `dwarf-debugmap`. It is tightly coupled to `SymbolFileDWARF`, `DWARFASTParserClang`, `DWARFCompileUnit`, `DebugMapModule`, and the executable `Symtab`. It also exposes separate debug info through `GetSeparateDebugInfo`, debug-info module statistics through `GetDebugInfoModules`, and type uniquing caches consumed by DWARF AST parsing.

## Risks
The class carries high coordination risk because it links addresses across executable and object-file address spaces. Stale OSO paths or modification times can select the wrong object file, and malformed symbol index/id ranges can send lookups to the wrong compile unit. The comment on compile-unit counting highlights a correctness limitation: one OSO may contain multiple compile units while the debug map presents only one upfront. Shared type caches also mean incorrect DIE identity or file-index handling can corrupt type resolution across OSOs.

## Test/build signals
Build coverage comes from the DWARF symbol-file plugin and LLDB core symbol interfaces. Useful runtime signals include loading Darwin-style debug-map binaries, resolving compile units/functions/variables from OSO files, verifying line-table address translation, inspecting `target modules dump separate-debug-info`, and checking type completion and global lookups across multiple OSO modules.
