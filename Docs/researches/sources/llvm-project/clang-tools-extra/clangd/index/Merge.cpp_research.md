# Research: sources/llvm-project/clang-tools-extra/clangd/index/Merge.cpp

## Purpose
Implements `MergedIndex`, which combines a fresher dynamic index with a broader but staler static index, plus `mergeSymbol()` metadata reconciliation.

## Important APIs/data structures
`isIndexAuthoritative()` checks whether the dynamic index covers a symbol's owning file. `MergedIndex` implements all query methods. `mergeSymbol()` combines locations, references, completion fields, docs, include headers, origins, and flags for matching symbol IDs.

## Control flow
`fuzzyFind()` collects dynamic results into a slab, queries static results, merges duplicates, drops static symbols from files covered by dynamic symbols, then emits unreported dynamic symbols. `lookup()` follows the same dynamic-first authority logic. `refs()` and `containedRefs()` emit dynamic results first and suppress static refs from files where dynamic has reference coverage. Relation queries return both indexes while deduplicating `(subject, object)` pairs.

## Dependencies
Depends on `Merge.h`, symbol/location/origin types, tracing, LLVM containers, and algorithms.

## Integration points
`FileIndex` derives from `MergedIndex` to merge main-file and preamble indexes. clangd can also merge live dynamic data with background/static indexes through this abstraction.

## Risks
Reference deduplication is coverage-based rather than exact because offsets may differ. Static relations can be stale because there is no authoritative filtering. `mergeSymbol()` returns shallow data owned by either source, so consumers must respect callback lifetime rules.

## Test/build signals
Tests should cover authoritative-file dropping, duplicate symbol merging, reference limit behavior, relation deduplication, include-header reference accumulation, and preference for code-generation suffixes like `.proto`.
