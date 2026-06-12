# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/FileIndexTests.cpp

## Purpose
This file tests clangd's per-file indexing machinery: `FileSymbols`, `FileIndex`, and `FileShardedIndex`. It validates symbol/ref/relation updates, preamble and main-file indexing, duplicate merging, include-header collection, reference counting, stale symbol deletion, concurrency, sharding, profiling, and macro indexing.

## Important APIs/Data Structures
- `FileSymbols`: stores symbol, ref, and relation slabs keyed by file and builds light/heavy indexes.
- `FileIndex`: maintains live preamble and main-file indexes and implements `SymbolIndex` queries.
- `FileShardedIndex`: splits serialized index data into source/header shards.
- `SymbolSlab`, `RefSlab`, `RelationSlab`, `Symbol`, `Ref`, `Relation`, and `SymbolID`: core index payloads.
- `FuzzyFindRequest`, `RefsRequest`, and `RelationsRequest`: query surfaces tested through helper functions.
- `TestTU`, `TestWorkspace`, `buildPreamble()`, `ParseInputs`, `MockFS`, and `buildCompilerInvocation()`: build AST/preamble inputs for indexing.
- `IncludeGraph`, `IndexFileIn`, `IndexContents`, `IndexType`, `DuplicateHandling`, and `MemoryTree`: support content reporting, sharding, merge policy, and profiling.

## Control Flow
The `FileSymbolsTest` cases update synthetic slabs, build indexes, check overlap and duplicate merging, preserve snapshots after removal, count references only from main-file slabs, and report profile memory. The `FileIndexTest` cases build test translation units and update preamble or main-file indexes, then query symbols, refs, relations, include headers, template labels, stale preamble replacement, thread-safe concurrent `updateMain()`, memory profiles, and macro flags. `RebuildWithPreamble` drives the actual preamble build callback and verifies only preamble symbols are indexed. `FileShardedIndexTest.Sharding` constructs a serialized `IndexFileIn` with symbols, refs, relations, source graph, and compile command, then verifies which data belongs to each shard.

## Dependencies
The file includes clangd index, compiler, headers, parsed AST, sync API, test filesystem, test TU/workspace, URI, include-cleaner records, serialization, threading, Clang compiler invocation/tooling, LLVM allocator/arrays, and GTest/GMock. It uses in-memory filesystem and synthetic test workspaces rather than a real project scan.

## Integration Points
`FileIndex` is clangd's dynamic index for currently open files and preambles. It feeds fuzzy find, references, relations, include insertion, and completion metadata. `FileShardedIndex` is relevant to serialized/background index data distribution by source URI.

## Risks
Index updates must be snapshot-safe: old query snapshots should survive file removal. Duplicate merging must combine declarations and definitions without losing origin information. Preamble updates must delete stale symbols when the same header is observed through a new main file. Concurrent `updateMain()` calls must not drop files. Sharding rules depend on URI ownership and include graph reachability, so incorrect shard assignment can omit symbols or relations.

## Test/Build Signals
The suite's `FileSymbolsTest.*`, `FileIndexTest.*`, and `FileShardedIndexTest.Sharding` cases signal correctness across synthetic slabs, AST-derived indexes, actual preamble callbacks, threaded updates, serialized sharding, and memory profiling.
