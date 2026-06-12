# Research: sources/llvm-project/lld/COFF/SymbolTable.cpp

## Purpose
Implements the COFF linker's central symbol resolution engine. It owns insertion and replacement rules for undefined, defined, lazy archive/object/DLL, import, synthetic, common, COMDAT, and absolute symbols; reports unresolved and duplicate symbols with source locations; handles COFF-specific compatibility features such as stdcall fixups, MinGW automatic import, `/alternatename`, `/aligncomm`, exports, ARM64EC aliasing/thunks, and LTO bitcode compilation handoff.

## Important APIs/Data Structures
Key exported methods are `SymbolTable::addUndefined`, `addRegular`, `addComdat`, `addCommon`, `addLazyArchive`, `addLazyObject`, `addLazyDLLSymbol`, `addImportData`, `addImportThunk`, `addSynthetic`, `addAbsolute`, `find`, `findMangle`, `findDefaultEntry`, `inferSubsystem`, `fixupExports`, `assignExportOrdinals`, `parseModuleDefs`, `resolveAlternateNames`, `resolveRemainingUndefines`, `reportUnresolvable`, `initializeLoadConfig`, `initializeECThunks`, `initializeSameAddressThunks`, and `compileBitcodeFiles`.

Internal helpers include `forceLazy` for materializing lazy inputs, `getSymbolLocations` variants for diagnostic reference trails, `UndefinedDiag` for grouped undefined-symbol reporting, `impSymbol` and `handleMinGWAutomaticImport` for import indirection, `checkLazyECPair` for ARM64EC paired-name archive consistency, `killAt` for MinGW decoration normalization, and export source priority helpers.

The implementation mutates `symMap` entries in place using `replaceSymbol` from `Symbols.h`, so a symbol's address is stable while its dynamic kind changes.

## Control Flow
Input file parsers call the `add*` methods as symbols are discovered. `insert` reserves a `SymbolUnion` slot and marks symbols as used by regular objects unless the source is bitcode. Defined symbols generally replace undefined or lazy symbols; lazy symbols trigger archive member/object/DLL loading when a matching undefined appears.

Before final output, `reportUnresolvable` performs an early undefined check, `loadMinGWSymbols` can force extra lazy inputs for MinGW stdcall and automatic imports, `resolveAlternateNames` wires weak aliases, and `resolveRemainingUndefines` turns weak aliases or local imports into definitions and reports the remaining unresolved symbols. Export processing parses `.def` files, normalizes decorated names, uniquifies by export name and source priority, sorts by name, and assigns ordinals.

ARM64EC-specific flows add entry/exit thunk mappings, pair mangled/demangled lazy names, rewrite import symbols for AMD64 objects, and create same-address thunk symbols by replacing original definitions with synthetic thunk definitions.

When bitcode files are present, `compileBitcodeFiles` identifies lazy bitcode libcall symbols, creates a `BitcodeCompiler`, adds all bitcode files, compiles them, parses the resulting object files, and appends them to `ctx.objFileInstances`.

## Dependencies
This file depends on COFF context/configuration, input files, chunks, PDB/CodeView location helpers, the LTO wrapper, driver file loading, symbol classes, LLVM COFF object APIs, `GlobPattern`, `parallelForEach`, `TimeTraceScope`, and common diagnostic/timer/memory helpers.

## Integration Points
`InputFiles` populate the table through `add*` APIs. `Driver` is invoked by lazy loading and `.def` buffer ownership. `Writer.cpp` consumes resolved symbols, exports, local import chunks, load config metadata, and ARM64EC thunk lists. `Symbols.cpp` supplies symbol behavior used by resolution. LTO integration feeds compiled objects back into the object-file pipeline.

## Risks
The in-place replacement model is efficient but fragile: replacement sizes must match the actual concrete symbol type and preserve name/usage fields. Undefined diagnostics rely on debug-info availability and can miss locations when symbols or chunks lack line data. ARM64EC paired-name and weak-alias logic has many compatibility branches where small ordering changes can select different archive members. MinGW automatic import deliberately rewrites variable references through IAT entries and depends on later pseudo-relocation generation. Export uniquing depends on source priority and may silently override lower-priority entries.

## Test/Build Signals
Relevant signals include COFF link tests for unresolved/duplicate diagnostics, lazy archive extraction, `/force`, `/alternatename`, `/def`, `/export`, `/kill-at`, stdcall fixups, MinGW auto-import and pseudo-relocs, `/guard` load-config references, ARM64EC/ARM64X hybrid symbol behavior, and LTO bitcode links. Build coverage comes through the COFF lld target and the Common diagnostics/memory/timer libraries.
