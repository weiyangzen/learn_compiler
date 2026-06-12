# Research: sources/llvm-project/lld/COFF/Symbols.h

## Purpose
Defines the COFF symbol class hierarchy and in-place replacement machinery used by the linker. These types represent regular, common, absolute, synthetic, lazy, undefined, import data, import thunk, and local import symbols.

## Important APIs/Data Structures
`Symbol::Kind` orders symbol kinds, with lower defined kinds preferred in precedence checks. `Symbol` stores bitfields for external/COMDAT state, symbol table emission, regular-object use, lazy archive load state, GC root status, runtime pseudo-reloc status, deferred undefined handling, LTO inline eligibility, weak state, anti-dependency state, and lazily materialized name storage.

Derived classes include `Defined`, `DefinedCOFF`, `DefinedRegular`, `DefinedCommon`, `DefinedAbsolute`, `DefinedSynthetic`, `LazyArchive`, `LazyObject`, `LazyDLLSymbol`, `Undefined`, `DefinedImportData`, `DefinedImportThunk`, and `DefinedLocalImport`. Inline `Defined::getRVA` and `Defined::getChunk` dispatch by kind. `SymbolUnion` reserves storage for all concrete symbols, and `replaceSymbol<T>` placement-news a replacement while preserving `canInline` and `isUsedInRegularObj`.

## Control Flow
Input parsing and symbol resolution allocate a `SymbolUnion` slot once, then replace its concrete type as stronger information appears. Writers query symbols through virtual-like kind switches rather than C++ virtual methods. Undefined symbols may refer to weak aliases and resolve later to defined symbols.

## Dependencies
The header depends on COFF chunks, config, common LLVM/memory helpers, LLVM array refs, LLVM object archive/COFF declarations, and import/input file forward declarations.

## Integration Points
`SymbolTable.cpp` constructs and replaces symbols. `Symbols.cpp` implements common behavior. `Writer.cpp` reads chunk/RVA/liveness information and emits symbol-table entries, imports, guard tables, pseudo-relocs, and ARM64EC metadata based on these classes. `InputFiles` populate `DefinedCOFF` and lazy symbol forms.

## Risks
Symbol classes must stay trivially destructible and fit inside `SymbolUnion`. Adding a symbol field can break memory size assumptions or raw-copy replacement paths. Inline kind switches must be updated whenever a new kind is added. `DefinedRegular` stores a `SectionChunk **` through `c->repl`, so ICF replacement and chunk lifetime are critical.

## Test/Build Signals
Build-time `static_assert`s validate `SymbolUnion` fit and replacement assumptions. Runtime coverage comes from all COFF tests involving symbol precedence, weak aliases, ICF, imports, pseudo-relocs, symbol-table output, and ARM64EC hybrid symbols.
