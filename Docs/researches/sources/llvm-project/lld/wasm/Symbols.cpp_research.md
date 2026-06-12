# Research: sources/llvm-project/lld/wasm/Symbols.cpp

## Purpose
`Symbols.cpp` implements common behavior for wasm symbol classes: stringification, demangling, kind/type queries, liveness propagation, import/export policy, output index storage, function/table/global/tag index access, data address calculation, lazy extraction, and trace messages.

## Important APIs/Data Structures
Important APIs include `toString(Symbol)`, `maybeDemangleSymbol`, `toString(Symbol::Kind)`, `Symbol::getWasmType`, `Symbol::getSignature`, `Symbol::getChunk`, `Symbol::isDiscarded`, `Symbol::isLive`, `Symbol::markLive`, output/GOT index setters, import/export predicates, `FunctionSymbol` index/table methods, `DefinedData` address methods, `GlobalSymbol`, `TagSymbol`, and `TableSymbol` index methods, `LazySymbol::extract`, and trace printing. Constants include `defaultModule`, `functionTableName`, and `memoryName`.

## Control Flow
Symbol-table methods construct or replace symbols. Later phases query symbols for type, liveness, imports/exports, chunk ownership, and output indices. `markLive()` propagates from symbols to files, chunks, merge pieces, globals, tags, and tables. Function/table/global/tag setters are called by writer/synthetic sections when assigning output indices. Lazy extraction flips the file’s lazy bit and re-enters `symtab->addFile()`.

## Dependencies
This file depends on `Symbols.h`, `Config`, `InputChunks`, `InputElement`, `InputFiles`, `OutputSections`, `OutputSegment`, `SymbolTable`, lld diagnostics/memory, and LLVM demangling.

## Integration Points
`SymbolTable.cpp` owns resolution and calls symbol constructors/replacement helpers from `Symbols.h`. `MarkLive.cpp` relies on `markLive()` and `isLive()`. `Relocations.cpp` uses import/export/GOT/type predicates and output indices. `MapFile.cpp` uses symbol stringification and chunk/address queries. `InputFiles.cpp` creates defined/undefined/local symbols while parsing.

## Risks
Liveness is spread across symbol `referenced`, input file, chunk, merge piece, and element state; missing one propagation path can break GC. Export policy combines shared, weak, hidden, export-all, export-dynamic, and explicit export flags. Undefined function stubs redirect function-index queries. Data VAs differ for TLS and absolute symbols. Lazy extraction mutates linker state during symbol resolution.

## Test/Build Signals
Tests should cover demangling and `__main_argc_argv`, export/import predicates, hidden/local/weak/no-strip flags, GC marking for chunks and merge pieces, TLS data addresses, GOT/output index assertions, undefined stubs, table/global/tag indices, lazy archive extraction, and trace-symbol output.
