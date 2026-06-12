# Research: sources/llvm-project/clang-tools-extra/clangd/index/MemIndex.cpp

## Purpose
Implements a simple in-memory `SymbolIndex` optimized for cheap construction over small datasets. It supports fuzzy lookup, ID lookup, refs, outgoing contained refs, relations, reverse override relations, indexed-file checks, and memory estimates.

## Important APIs/data structures
`MemIndex::build()` takes ownership of slabs. Query implementations operate over `Index`, `Refs`, `Relations`, `ReverseRelations`, `Files`, and `IdxContents`. Fuzzy search uses `FuzzyMatcher`, `TopN`, and `quality()`.

## Control flow
`fuzzyFind()` scans all symbols, filters by scope and completion flag, scores name matches, and returns top results. `lookup()` probes requested IDs. `refs()` iterates requested symbol refs with kind and limit filtering. `containedRefs()` scans all refs for refs whose container is the requested symbol and whose kind is supported. Relation queries collect object IDs and reuse `lookup()` before invoking callbacks.

## Dependencies
Depends on `MemIndex.h`, `FuzzyMatch`, `Quality`, tracing, and index data structures.

## Integration points
Used as the light live index for main-file data, as an empty/default index in `FileIndex`, and as an optional loaded static index when Dex is disabled.

## Risks
Most queries are linear or map scans, so performance degrades on large datasets. `containedRefs()` scans all refs. Relation limits are applied while collecting object IDs, and only existing objects returned by lookup produce callbacks.

## Test/build signals
Tests should compare `MemIndex` behavior with `Dex` for fuzzy, refs, contained refs, relation, and indexed-files queries, especially limit and filter semantics.
