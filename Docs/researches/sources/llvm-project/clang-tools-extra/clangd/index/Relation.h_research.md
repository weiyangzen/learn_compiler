# Research: sources/llvm-project/clang-tools-extra/clangd/index/Relation.h

## Purpose
Defines symbol-to-symbol relations and their immutable slab container. The model is RDF-like subject-predicate-object data specialized to clangd index relations.

## Important APIs/data structures
`RelationKind` currently supports `BaseOf` and `OverriddenBy`. `Relation` stores `Subject`, `Predicate`, and `Object` with equality and SPO ordering. `RelationSlab` stores a sorted vector and exposes `lookup()`, iteration, size, and memory usage. `RelationSlab::Builder` appends and freezes relations.

## Control flow
Clients construct relations and insert them into a builder. After `build()`, the slab is sorted and can be binary-searched by subject and predicate.

## Dependencies
Depends on `SymbolID` and LLVM iterator ranges.

## Integration points
Used by `SymbolCollector` for inheritance/override relations, by `MemIndex` for relation maps, by `MergedIndex` for deduplicated relation query results, and by serialization.

## Risks
The relation vocabulary is intentionally small. Callers must ensure object symbols can be looked up later; collection comments note that dangling relations may exist when related symbols are not indexed.

## Test/build signals
Tests should cover ordering, lookup, deduplication, and compatibility with `RelationsRequest` semantics.
