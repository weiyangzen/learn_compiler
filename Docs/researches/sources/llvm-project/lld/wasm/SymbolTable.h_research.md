# Research: sources/llvm-project/lld/wasm/SymbolTable.h

## Purpose
`SymbolTable.h` declares the central wasm symbol registry. It provides the public operations used by input-file parsing and driver phases to add, find, replace, wrap, lazily extract, synthesize, and post-process symbols.

## Important APIs/Data Structures
`SymbolTable` exposes `symbols`, `addFile`, `compileBitcodeFiles`, `find`, `replace`, `trace`, add methods for shared/defined/undefined functions/data/globals/tags/tables, `resolveIndirectFunctionTable`, `addLazy`, `addComdat`, synthetic/optional symbol creation, `handleSymbolVariants`, `handleWeakUndefines`, `createUndefinedStub`, and `wrap`. Private storage includes `symMap`, `symVector`, `symVariants`, `stubFunctions`, `comdatGroups`, and `lto`. The global `extern SymbolTable *symtab` is the process-wide table for a link.

## Control Flow
The driver creates `symtab`, then input files add symbols through type-specific methods. After initial parsing, the driver triggers LTO, optional symbol creation, variant resolution, wrapping, weak undefined handling, and indirect table resolution. Consumers use `symbols()` for whole-table scans.

## Dependencies
The header depends on `InputFiles`, `LTO`, `Symbols`, lld LLVM aliases, LLVM cached hash strings, dense sets, wasm traits, and optional support. It forward-declares `InputSegment`.

## Integration Points
`InputFiles.cpp` is the primary producer of symbol entries. `Driver.cpp` is the phase orchestrator. `Relocations.cpp`, `MarkLive.cpp`, and `Symbols.cpp` rely on table lookups and synthetic stub/table creation. `LTO.cpp` is accessed through the private compiler pointer.

## Risks
The global `symtab` simplifies access but assumes one active link context and correct reset behavior. The API exposes many type-specific paths; adding a new wasm symbol kind or changing resolution rules requires coordinated updates across parsing, symbols, relocation scanning, and writer code.

## Test/Build Signals
Build signals include compile errors when symbol constructors or types drift. Behavioral tests should cover all public add paths, global lookup/replacement, tracing, wrapping, COMDAT uniqueness, LTO compilation, optional symbol behavior, and symbol variant cleanup.
