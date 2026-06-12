# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/BackgroundIndexTests.cpp

## Purpose
`BackgroundIndexTests.cpp` tests clangd's background indexer, shard storage/load behavior, rebuild policy, background work queue, config integration, reference counting, include graph capture, and memory profiling.

## Important APIs/Data Structures
The file uses `BackgroundIndex`, `BackgroundIndexStorage`, `BackgroundIndexRebuilder`, `BackgroundQueue`, `FileSymbols`, `SwapIndex`, `MemIndex`, `MockFS`, `OverlayCDB`, `MockCompilationDatabase`, `TestTU`, `Annotations`, `IncludeGraphNode`, `SymbolSlab`, `RefSlab`, and `FileDigest`. The local `MemoryShardStorage` implements in-memory `storeShard()` and `loadShard()` and tracks accessed shard paths/cache hits. gMock matchers check symbol names, qualified names, declarations, definitions, file URIs, include nodes, diagnostics flags, and reference counts.

## Control Flow
`BackgroundIndexTest` prevents thread starvation, then individual tests set up mock filesystem contents, compile commands, storage, and a background index. Tests enqueue files by setting compile commands, wait with `blockUntilIdleForTest()`, and query symbols/references/includes through index helpers. Shard tests serialize and reload index files; queue tests run worker threads over priority, boost, duplicate, and progress scenarios. `BackgroundIndexRebuilderTest` mutates a `FileSymbols` source and verifies when the swap index is rebuilt during TU indexing or shard loading.

## Dependencies
The file depends on clangd compile-command, config, header, sync API, filesystem, test TU, background-index, background-rebuild, and memory index components. It also uses Clang tooling compilation database/argument adjusters, LLVM scoped printing/STL helpers, gMock/gTest, threading primitives, and serialized index file readers/writers.

## Integration Points
These tests validate the persistent project index used by clangd for cross-file features. They cover interactions with config-driven compile-flag edits and background-index skipping, command hashing, shard cache invalidation, include graph persistence, recompilation after command/file changes, and queue behavior shared by background indexing workers.

## Risks
The tests involve asynchronous indexing and can be sensitive to scheduling, hence explicit test starvation prevention and idle waits. Shard serialization expectations can drift with index format changes. Path normalization tests are platform-sensitive, and command-line hashing must distinguish meaningful compile flag changes without causing unnecessary reindexing.

## Test/Build Signals
The file is compiled into `ClangdTests`. Passing signals include successful `BackgroundIndexTest.*`, `BackgroundIndexRebuilderTest.*`, `BackgroundQueueTest.*`, and `BackgroundIndex.Profile` tests with deterministic idle completion, expected fuzzy-find results, shard cache hits, include graph nodes, and queue progress counters.
