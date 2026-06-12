# Research: sources/llvm-project/lld/wasm/SymbolTable.cpp

## Purpose
`SymbolTable.cpp` implements wasm symbol resolution. It ingests parsed input files, resolves defined/undefined/lazy/shared symbols, manages COMDAT groups, performs LTO replacement, handles function signature variants, creates synthetic/optional symbols, resolves the indirect function table, and creates unreachable stubs for weak undefined or signature-mismatched functions.

## Important APIs/Data Structures
Important APIs include `addFile`, `compileBitcodeFiles`, `find`, `replace`, all `addDefined*`, `addUndefined*`, `addShared*`, `addLazy`, `addComdat`, synthetic/optional symbol creators, `resolveIndirectFunctionTable`, `handleSymbolVariants`, `handleWeakUndefines`, `createUndefinedStub`, `wrap`, and `trace`. Data structures include `symMap`, `symVector`, `symVariants`, `stubFunctions`, `comdatGroups`, and `lto`.

## Control Flow
`addFile()` dispatches by file kind and lazy state. Symbol insertion creates placeholder `SymbolUnion` storage and records tracing/regular-object use. Defined additions check type compatibility and use `shouldReplace()` for weak/strong/shared/duplicate precedence. Undefined additions may extract lazy files, update import attributes, or create signature variants. Shared additions satisfy undefineds but do not override local definitions. LTO compiles bitcode files and parses generated objects. Variant handling later keeps the real definition and replaces mismatched variants with unreachable functions.

## Dependencies
This file depends on `Config`, `InputChunks`, `InputElement`, `WriterUtils`, common linker context, LLVM wasm/object types, and the `BitcodeCompiler` interface.

## Integration Points
`InputFiles.cpp` calls the `add*` methods while parsing. `Driver.cpp` orchestrates file addition, LTO, wrapping, optional symbols, variant handling, weak undefined handling, and table resolution. `Symbols.cpp` supplies symbol state/query operations. `Relocations.cpp` calls `createUndefinedStub()` for unresolved callable functions.

## Risks
Resolution policy is high risk: wrong replacement logic changes program semantics. Function signatures require wasm-specific handling because direct calls must validate exactly. Lazy extraction can recursively call `addFile()`. LTO placeholders have incomplete signatures/types until native objects are produced. COMDAT selection can turn definitions into undefineds. Indirect table resolution must respect reserved symbol constraints and import/export options.

## Test/Build Signals
Tests should cover weak/strong duplicate resolution, `--allow-multiple-definition`, shared symbol precedence, lazy archive extraction, `--trace-symbol`, COMDAT, every symbol kind’s type mismatch, function signature mismatch variants, weak undefined stubs, LTO object replacement, `--wrap`, and indirect function table import/export/definition cases.
