# Research: sources/llvm-project/lld/wasm/InputElement.h

## Purpose
`InputElement.h` defines lightweight representations for non-chunk wasm entities that still need liveness and output indices: globals, tags, and tables. These elements complement `InputChunk`, which models byte-bearing code/data/custom section content.

## Important APIs/Data Structures
`InputElement` stores the owning `ObjFile`, live bit, element name, and optional assigned output index. It exposes `getName`, `getAssignedIndex`, `hasAssignedIndex`, and `assignIndex`. `InputGlobal` stores `WasmGlobalType` and `WasmInitExpr`, with `setPointerValue()` for linker-updated pointer globals. `InputTag` stores a tag `WasmSignature`. `InputTable` stores `WasmTableType` and supports `setLimits()`. The helper `intConst()` builds i32/i64 constant init expressions based on wasm32/wasm64 mode.

## Control Flow
`ObjFile::parse()` creates input globals, tags, and tables from wasm object sections. Synthetic globals/tables are also created in `Driver.cpp` and `SymbolTable.cpp`. Writer-side code assigns output indices with `assignIndex()`. `Symbol::markLive()` and `MarkLive` set the element `live` bit for defined global/tag/table symbols.

## Dependencies
The header depends on `Config`, `InputFiles`, `WriterUtils`, LLVM wasm object types, and lld LLVM aliases. It uses `ctx.arg.gcSections` and `ctx.arg.is64`, so even construction and constant expression helpers are configuration-sensitive.

## Integration Points
`Symbols.cpp` maps `DefinedGlobal`, `DefinedTag`, and `DefinedTable` symbols to these elements for liveness and output-index queries. `SymbolTable.cpp` creates synthetic and optional global/table elements. `MapFile.cpp` prints globals from output sections using assigned indices.

## Risks
Assigned indices are optional and asserted on access, so writer ordering must assign indices before symbol index queries. `setPointerValue()` depends on the final wasm width mode. The liveness default changes with `--gc-sections`, so elements created before configuration is finalized would be incorrect; the driver finalizes config before creating synthetics and parsing inputs.

## Test/Build Signals
Tests should cover wasm32 and wasm64 synthetic global init values, table definition/import resolution, tag signature handling, GC of unused globals/tags/tables, shared-memory TLS globals, and map output for globals. Assertion builds help catch unassigned index reads.
