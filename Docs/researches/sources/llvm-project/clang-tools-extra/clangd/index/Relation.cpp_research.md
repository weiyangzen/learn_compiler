# Research: sources/llvm-project/clang-tools-extra/clangd/index/Relation.cpp

## Purpose
Implements printing, lookup, and freezing for relation slabs. Relations represent indexed edges such as inheritance and overrides.

## Important APIs/data structures
`operator<<(RelationKind)` prints `BaseOf` or `OverriddenBy`. `operator<<(Relation)` prints subject, predicate, and object IDs. `RelationSlab::lookup()` uses binary search over sorted relations. `RelationSlab::Builder::build()` sorts and deduplicates relations.

## Control flow
Builders collect relations in arbitrary order. Build sorts them in subject-predicate-object order and removes duplicates. Lookup performs `equal_range` using only subject and predicate, returning all matching object relations.

## Dependencies
Depends on `Relation.h` and standard algorithms through LLVM sort/unique usage.

## Integration points
`SymbolCollector` creates relations from Clang indexing relations. `MemIndex`, `MergedIndex`, and serialization consume `RelationSlab`.

## Risks
Only enum values handled in the switch are valid; adding a new relation kind requires updating printing and likely query logic. Lookup assumes the slab is sorted by builder semantics.

## Test/build signals
Tests should verify duplicate removal, lookup ranges for multiple objects, output formatting, and behavior with no matching relation.
