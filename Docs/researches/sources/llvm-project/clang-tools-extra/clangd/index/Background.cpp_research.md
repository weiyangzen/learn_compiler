# Research: sources/llvm-project/clang-tools-extra/clangd/index/Background.cpp

## Purpose
`Background.cpp` implements clangd's background indexer. It watches compile command changes, loads persisted index shards, schedules indexing tasks, runs static indexing actions in worker threads, stores fresh shards, updates in-memory symbol slabs, and triggers serving-index rebuilds.

## Important APIs/data structures
The file implements `BackgroundIndex` construction/destruction, `changedFilesTask`, `indexFileTask`, `boostRelated`, `update`, `index`, `loadProject`, and `profile`. Helpers include `getAbsolutePath`, `shardIsStale`, and `filenameWithoutExtension`. Core state includes `FileSymbols IndexedSymbols`, `BackgroundIndexRebuilder Rebuilder`, `ShardVersions`, `BackgroundIndexStorage::Factory`, `BackgroundQueue`, worker `AsyncTaskRunner`, and CDB watch subscription.

## Control flow
Construction starts worker threads that repeatedly call `Queue.work` and notify the rebuilder when idle. A CDB change enqueues a high-priority shard-loading task. Loading restores available shards, accepts them into memory, checks staleness against current file digests, and returns TUs needing reindexing. Index tasks fetch compile commands, build compiler invocations and instances, run `createStaticIndexingAction`, mark diagnostics-derived error state, then call `update` to shard, store, and publish changed file slabs.

## Dependencies
This implementation depends on compiler setup, config, headers, source code utilities, URI resolution, background shard loading, file index/mem index/ref/relation/serialization/symbol collector APIs, threading, tracing, logging, virtual filesystems, Clang frontend actions, LLVM path/hash/threading utilities, and the global compilation database.

## Integration points
`BackgroundIndex` is a `SwapIndex`, so clangd features can query its current serving index while workers update source slabs behind it. It subscribes to `GlobalCompilationDatabase` changes, uses `ThreadsafeFS` for file reads, stores shards through `BackgroundIndexStorage`, and rebuilds serving indexes via `BackgroundIndexRebuilder`.

## Risks
Index data may be stale between file changes, shard loading, and rebuilds. The code accepts stale shards for startup speed and schedules reindexing later. Concurrent indexing can publish an older shard after a newer one in rare cases noted by the implementation. Compile-command changes are deduplicated by task key, so reindexing on flags is intentionally limited. Indexing runs Clang in-process and could crash the process on severe frontend bugs.

## Test/build signals
Tests should cover CDB-triggered enqueueing, shard load/staleness behavior, priority boosting for headers, in-memory updates, disk storage interactions, background policy skip config, idle blocking, and memory profiling. Build signals come from compatibility with Clang frontend/indexing APIs and clangd index data structures.
