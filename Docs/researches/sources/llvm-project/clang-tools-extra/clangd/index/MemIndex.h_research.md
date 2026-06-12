# Research: sources/llvm-project/clang-tools-extra/clangd/index/MemIndex.h

## Purpose
Declares the naive in-memory symbol index implementation. It is suitable for small dynamic datasets and can optionally own backing slabs or external payloads.

## Important APIs/data structures
`MemIndex` implements all `SymbolIndex` methods. Constructors populate maps from symbol ranges, ref ranges, relation ranges, optional file sets, index contents, and payload ownership. Internal maps include symbol ID to `Symbol*`, symbol ID to `ArrayRef<Ref>`, relation maps keyed by `(SymbolID, predicate)`, reverse relation maps, and indexed file names.

## Control flow
Template constructors build the lookup structures eagerly from supplied ranges. Payload constructors retain moved backing data through a shared `KeepAlive` object and record backing memory size.

## Dependencies
Depends on `Index.h`, `Relation.h`, LLVM string sets, mutex-related support through inherited index patterns, and standard memory facilities.

## Integration points
Built by `MemIndex::build()` from slabs, by `FileSymbols::buildIndex()` for light dynamic indexes, and by `loadIndex()` when Dex is not requested.

## Risks
The non-owning constructor requires all supplied symbols and refs to outlive the index. Reverse relations are currently populated only for `OverriddenBy`. The `KeepAlive` technique is intentionally described as a poor man's move-only `std::any`.

## Test/build signals
Construction tests should cover owning and non-owning modes, file-coverage setup, reverse override relation population, and memory estimate inclusion of backing data.
