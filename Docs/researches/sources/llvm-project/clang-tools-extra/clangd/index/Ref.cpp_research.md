# Research: sources/llvm-project/clang-tools-extra/clangd/index/Ref.cpp

## Purpose
Implements printing and slab construction for symbol references. It turns mutable inserted refs into an immutable `RefSlab` grouped by symbol ID.

## Important APIs/data structures
`operator<<(RefKind)` prints bitset names. `operator<<(const Ref&)` prints location and kind. `RefSlab::Builder::insert()` interns file URI strings and inserts unique entries. `RefSlab::Builder::build()` groups refs by symbol and copies sorted contiguous arrays into an arena.

## Control flow
Inserted refs are stored in a `DenseSet` to deduplicate. Build flattens entries to `(SymbolID, Ref*)`, sorts by symbol, gathers each group, sorts refs by location/kind/container for stable display order, and stores arrays in the arena.

## Dependencies
Depends on `Ref.h` and LLVM STL extras for sorting helpers.

## Integration points
`SymbolCollector`, `FileSymbols`, serialization, and index implementations use `RefSlab` as the ownership container for references.

## Risks
Deduplication uses the `DenseMapInfo<Entry>` equality declared in the header, so container differences are not part of the hash/equality key there. File URI lifetime depends on string interning into the arena.

## Test/build signals
Tests should verify duplicate suppression, grouping by symbol, stable order, correct printed bitsets, and preservation of URI strings after builder destruction.
