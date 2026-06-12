# Research: sources/llvm-project/lld/COFF/SymbolTable.h

## Purpose
Declares the COFF linker's `SymbolTable`, the public API for collecting, resolving, diagnosing, and transforming all symbols seen during a COFF link. It is the contract used by input readers, the driver, LTO, export handling, ARM64EC thunk setup, and the writer.

## Important APIs/Data Structures
`WrappedSymbol` records the original, `__real_`, and `__wrap_` symbols for wrapping. `SymbolTable` stores the `COFFLinkerContext`, target machine, entry symbol, local import chunks, ARM64EC export and same-address thunk lists, exports, directive exports, `.edata` boundaries, delayed-load helper, wrapped symbols, alternate names, `/aligncomm` values, bitcode files, and load-config metadata.

Public methods cover undefined resolution (`reportUnresolvable`, `resolveRemainingUndefines`, `resolveAlternateNames`), MinGW import handling (`loadMinGWSymbols`, `handleMinGWAutomaticImport`), lookup (`find`, `findUnderscore`, `findMangle`, `mangle`), entry/subsystem inference, LTO compilation, root/synthetic/absolute/import/regular/common/COMDAT/lazy symbol addition, libcall tracking, ARM64EC thunk initialization, duplicate reporting, export fixup/ordinal parsing, `.def` parsing, and printing.

Private state includes `DenseMap<CachedHashStringRef, Symbol *> symMap`, the `BitcodeCompiler`, entry/exit thunk maps, and helper methods for insertion, prefix lookups, and problem diagnostics.

## Control Flow
The header defines a table where all symbol addition goes through kind-specific `add*` methods. These methods select the strongest representation for a name and may load lazy files. After parsing, users run alternate-name resolution, unresolved diagnostics, LTO compilation, export fixups, and writer-facing metadata initialization.

## Dependencies
The declaration depends on COFF input files, LTO support, LLVM cached hash strings, dense maps, small pointer sets, raw streams, and COFF machine types. It forward-declares chunks, symbols, thunk chunks, and the context to avoid pulling in full writer details.

## Integration Points
Input file classes call `add*` during parsing. The COFF driver uses module-definition and alternate-name parsing. `Writer.cpp` reads public fields such as `exports`, `localImportChunks`, `sameAddressThunks`, `loadConfigSym`, and `.edata` boundaries. LTO uses `bitcodeFileInstances` and `compileBitcodeFiles`.

## Risks
Many fields are public for cross-stage coordination, so invariants are distributed across source files. `forEachSymbol` iterates hash-table order and is explicitly nondeterministic. The machine field controls x86 name mangling and ARM64EC behavior, so an unknown or mismatched machine can corrupt lookup behavior.

## Test/Build Signals
Compilation catches interface drift with `Symbols.h`, `InputFiles.h`, `Writer.cpp`, and LTO. Behavioral validation comes from COFF tests exercising symbol precedence, exports, LTO, MinGW compatibility, and ARM64EC hybrid links.
