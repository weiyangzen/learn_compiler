# Research: sources/llvm-project/clang-tools-extra/clangd/index/Background.h

## Purpose
`Background.h` declares clangd's background indexing subsystem: shard storage, priority queueing, and the `BackgroundIndex` serving index that is built asynchronously from compile commands.

## Important APIs/data structures
`BackgroundIndexStorage` declares `storeShard`, `loadShard`, and `Factory`, plus `createDiskBackedStorageFactory`. `BackgroundQueue` defines `Task`, `Stats`, `push`, `append`, `boost`, `work`, `stop`, `preventThreadStarvationInTests`, and `blockUntilIdleForTest`. `BackgroundIndex` derives from `SwapIndex`, exposes `Options`, `enqueue`, `boostRelated`, `stop`, `blockUntilIdleForTest`, and `profile`, and owns indexing state including `ShardVersion`, `FileSymbols`, `BackgroundIndexRebuilder`, shard versions, queue, thread pool, and CDB subscription.

## Control flow
Clients enqueue changed files; the background queue processes shard-loading and indexing tasks on worker threads. Tasks may be prioritized or boosted by tag. The background index updates file-symbol slabs and periodically swaps a rebuilt query index into service. Stop signals shut down the rebuilder and queue, and destruction waits for workers.

## Dependencies
The header depends on global CDB, source code, background rebuild, file index, symbol index, serialization, context, memory profiling, path/threading/threadsafe FS support, Clang tooling compilation database types, LLVM string maps/threading, and standard concurrency containers.

## Integration points
The background index plugs into clangd's index stack as a `SwapIndex`. Storage factories connect it to disk-backed shard persistence. Queue progress callbacks feed status reporting, while context providers make per-file clangd config available during background work.

## Risks
The API is asynchronous, so index results become available later and tests must synchronize through `blockUntilIdleForTest`. Queue deduplication and priority boosting affect what work actually runs. Storage factories must be thread-safe and non-null. `stop` discards remaining tasks after current work finishes.

## Test/build signals
The header exposes test hooks for idle waiting, starvation prevention, and rebuild thresholds through related types. Build signals include successful integration with `SwapIndex`, `FileSymbols`, serialization, and threading support.
