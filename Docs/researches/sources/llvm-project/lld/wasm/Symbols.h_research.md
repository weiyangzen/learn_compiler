# Research: sources/llvm-project/lld/wasm/Symbols.h

## Purpose
Defines the WebAssembly lld symbol class hierarchy and the core per-symbol state used by symbol resolution, relocation scanning, import/export calculation, and output symbol table generation. It distinguishes functions, data, globals, tags, tables, sections, shared-library symbols, undefined symbols, and lazy archive members.

## Important APIs/Data Structures
- `Symbol` stores name, input file, kind, wasm flags, output symbol index, GOT index, import name/module overrides, and liveness/export/import/reference state bits.
- `FunctionSymbol`, `DataSymbol`, `GlobalSymbol`, `TableSymbol`, and `TagSymbol` add type-specific index spaces and type metadata such as `WasmSignature`, `WasmGlobalType`, and `WasmTableType`.
- `Defined*`, `Undefined*`, `Shared*`, `SectionSymbol`, and `OutputSectionSymbol` model resolution outcomes and metadata-only symbols.
- `LazySymbol` represents archive/start-lib members and can retain a function signature when replacing an undefined function.
- `SymbolUnion` and `replaceSymbol<T>` provide placement-new storage and in-place symbol-kind replacement while preserving selected state.

## Control Flow
Symbols are created by input/symbol-table code, then queried through predicates such as `isDefined`, `isUndefined`, `isShared`, `isUndefWeak`, and LLVM-style `classof`. Later phases assign function/table/global/tag/GOT/output-symbol indexes with setters declared here. `replaceSymbol` copies common state from an old symbol, reconstructs the new derived object in the same storage, and emits trace output if requested.

## Dependencies
Depends on local lld wasm configuration and input/output forward declarations, LLVM wasm object types, archive support, `StringRef`, and `std::optional`. Implementations of many methods are outside this header, so this file is an interface and layout contract.

## Integration Points
Used by `SyntheticSections.cpp` to deduplicate imports, emit linking/name/dylink metadata, and generate GOT/global relocation state. Used by `Writer.cpp` to decide imports, exports, liveness, table entries, constructors, and relocatable symbol-table contents. The symbol flags match WebAssembly linking metadata conventions.

## Risks
The packed bit fields and `SymbolUnion` size limit make ABI/layout changes sensitive. Index getters assert when called before assignment. Weak lazy symbols require callers to treat lazy and undefined states together. Stub functions intentionally validate calls while not occupying table entries, so table relocation logic must preserve that special case.

## Test/Build Signals
Build signals include C++ compilation of wasm lld and static assertions on `SymbolUnion`. Behavioral signals come from wasm lld tests covering weak undefineds, archives, imports/exports, GOT relocations, shared libraries, table indexes, and relocatable symbol tables.
