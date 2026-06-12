# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/SymbolFileDWARFDebugMap.cpp

## Purpose

`SymbolFileDWARFDebugMap.cpp` implements the Darwin debug-map symbol-file plugin. It lets LLDB debug a linked Mach-O executable whose full DWARF remains in original object files referenced by `N_OSO` stabs. The plugin discovers those object files, creates wrapper modules for them, maps their unlinked file addresses to executable addresses, and forwards most `SymbolFile` operations to the correct underlying `SymbolFileDWARF`.

## Important APIs and Data Structures

`SymbolFileDWARFDebugMap` implements plugin lifecycle, ability calculation, compile-unit parsing, symbol-context resolution, function/global/type/namespace lookup, type completion, declaration-context routing, line-table/address relinking, separate-debug-info reporting, debug-info module enumeration, compile-option collection, and frame-variable diagnostics.

`CompileUnitInfo` is the central record for an OSO entry. It stores the source file, object-file path, object modification time, symbol-index and symbol-id ranges, loaded OSO module information, load errors, compile-unit shared pointers, id-to-index mapping, and an object-file-to-executable `FileRangeMap`.

`m_debug_map` maps executable file-address ranges to `OSOEntry` records containing the executable symbol index and OSO file address. `m_func_indexes` and `m_glob_indexes` cache debug symbol indexes for code and data. `m_oso_map` shares OSO module state by object path and timestamp.

The nested `DebugMapModule` subclass of `Module` intercepts `GetSymbolFile`. When an OSO symbol file is created, it marks that `SymbolFileDWARF` as debug-map-backed and sets its file index to the OSO compile-unit index so DIE ids remain unique.

## Control flow

`InitOSO` is the discovery entry point. It runs once, rejects stripped or unsupported object-file types, scans the executable symbol table for `N_OSO` entries using Mach-O stab flags, gathers debug code/data symbol indexes, builds `m_debug_map`, and fills `m_compile_unit_infos` from adjacent `N_SO`/`N_OSO` symbol pairs and sibling ranges.

`GetModuleByCompUnitInfo` lazily loads each object file. It validates the OSO path and timestamp unless deterministic timestamp zero is used, supports archive-member paths, creates a fresh `DebugMapModule`, and records load errors for missing or stale debug map object files.

`CompileUnitInfo::GetFileRangeMap` builds address translations lazily. It finds corresponding code/data symbols in the OSO object symbol table, pairs executable addresses with object-file addresses, records ranges through `AddOSOFileRange`, finalizes the range map, and clears the OSO symbol table when it is no longer needed.

Compile-unit parsing creates executable-owned `CompileUnit` objects from `N_SO` paths, applies module source remapping, and registers additional DWARF compile units present in the OSO symbol file. Most parse APIs then lock the executable module mutex, locate the OSO `SymbolFileDWARF` for the compile unit, and delegate.

Address resolution starts in executable address space. `ResolveSymbolContext(Address, ...)` uses `m_debug_map` to find the containing executable symbol, resolves the owning `CompileUnitInfo`, translates the address into OSO file space, asks the OSO module to resolve it, and returns the delegated symbol context. The reverse direction is handled by `LinkOSOFileAddress`, `LinkOSOAddress`, and `LinkOSOLineTable`, which convert OSO addresses and line tables back to executable addresses.

Lookup APIs either route directly by compile unit/user id or iterate all OSO symbol files with `ForEachSymbolFile`. Function lookups remove results whose function address sections do not belong to the executable module, filtering debug info for object-file code that did not survive linking.

## Dependencies

The file depends on LLDB module, object-file, symbol, symtab, compile-unit, line-table, variable, type, range-map, structured-data, file-system, progress, and stack-frame APIs. It also depends on `SymbolFileDWARF`, `DWARFCompileUnit`, `DWARFDebugInfo`, `DWARFDebugAranges`, and DWARF logging.

Its external format dependency is Mach-O debug-map stabs, especially `N_SO`, `N_OSO`, code/data debug symbols, sibling indexes, symbol ids, object-file timestamps, and archive-member object paths.

## Integration points

The plugin manager integrates via `Initialize`, `Terminate`, `GetPluginDescriptionStatic`, and `CreateInstance`. It advertises normal DWARF capabilities only when OSO entries are present.

`SymbolFileDWARF` integration is tight: OSO symbol files call back into the debug map for compile-unit ownership, address relinking, line-table relinking, ARange addition, definition lookup, frame-variable errors, and separate-debug-info reporting. The debug map also uses `GetSymbolFileAsSymbolFileDWARF` to ensure OSO modules are handled only by the normal DWARF plugin.

LLDB's executable module is the public-facing module. OSO object modules are implementation details used to parse raw DWARF, but returned functions, line tables, variables, and addresses must be relinked to the executable module.

## Risks

Correctness depends on symbol-table ordering and ranges. `InitOSO` assumes each `N_OSO` follows its `N_SO`, sibling indexes bracket the compile unit's symbols, and symbol ids remain ordered enough for binary search. Corrupt or unusual stabs can misroute lookups.

OSO file validation can fail because object files moved, timestamps changed, archive members are missing, or deterministic timestamps hide changes. The code records errors, but missing OSO modules degrade nearly all debug info for the affected compile unit.

Address mapping is fragile. Code/data byte sizes may be zero, object and executable symbol names must match, dead-stripped code must be filtered, and variables with zero external addresses need special recovery through executable symbols.

Iteration over all OSO files can be expensive for large projects. Type completion, regex lookup, namespace lookup, and global/function searches may load many object files and parse substantial DWARF.

The function `LinkOSOAddress` returns true when no mapping is found, which preserves existing behavior but means callers must distinguish "already linked", "linked", and "not mapped but nonfatal" by resulting address state rather than the boolean alone.

## Test/Build Signals

Build signals include successful compilation with `SymbolFileDWARFDebugMap.h`, `SymbolFileDWARF.h`, LLDB symbol APIs, and `DebugMapModule`'s `Module` override. Plugin registration should expose the `dwarf-debugmap` plugin and advertise capabilities only for executable/shared-library/dynamic-linker object files with valid OSO stabs.

Behavioral tests should cover discovery of multiple OSO entries, missing and stale object-file diagnostics, archive-member OSO loading, compile-unit creation from `N_SO`, address and line-table relinking, function lookup filtering for dead-stripped functions, global-variable lookup across OSOs, type completion across object files, Objective-C implementation lookup, separate-debug-info status output, and frame-variable errors when an OSO cannot be loaded.

