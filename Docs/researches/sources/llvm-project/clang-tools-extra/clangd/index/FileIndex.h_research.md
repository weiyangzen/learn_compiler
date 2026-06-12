# Research: sources/llvm-project/clang-tools-extra/clangd/index/FileIndex.h

## Purpose
Declares dynamic indexing abstractions for symbols associated with files. The header describes how clangd maintains file-granular slabs, rebuilds in-memory indexes, and combines main-file and preamble data.

## Important APIs/data structures
`IndexType` selects light `MemIndex` versus heavy `Dex`. `DuplicateHandling` controls symbol deduplication. `FileSymbols` stores per-key symbol/ref/relation snapshots and can build a `SymbolIndex`. `FileIndex` derives from `MergedIndex` and exposes `updatePreamble()`, `updateMain()`, and `profile()`. `FileShardedIndex` converts a TU-wide `IndexFileIn` into source-file shards.

## Control flow
The intended flow is AST or serialized input to slabs, slabs into `FileSymbols::update()`, `buildIndex()` to produce an index snapshot, then `SwapIndex` publication in `FileIndex`. `FileShardedIndex::getAllSources()` and `getShard()` support background-style shard persistence and replay.

## Dependencies
Depends on headers for include graphs, include-cleaner pragmas, index interfaces, merge logic, serialization types, path support, and Clang AST/preprocessor declarations.

## Integration points
Used by clangd's live AST pipeline and standard-library indexing. Exposes `indexMainDecls()` and `indexHeaderSymbols()` for unit tests and for other index builders that need slabs.

## Risks
The snapshot model relies on shared ownership of slabs and careful pointer lifetime when building indexes. `SupportContainedRefs` affects whether downstream indexes can answer outgoing-call queries. Preamble symbols intentionally omit some main-file definition/reference data.

## Test/build signals
Header-level tests should instantiate `FileSymbols`, `FileIndex`, and `FileShardedIndex`. Behavioral tests should verify update/removal semantics, memory profiling, and tuple outputs from `indexMainDecls()` and `indexHeaderSymbols()`.
