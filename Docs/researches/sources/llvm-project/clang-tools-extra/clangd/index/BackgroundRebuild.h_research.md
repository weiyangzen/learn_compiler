# Research: sources/llvm-project/clang-tools-extra/clangd/index/BackgroundRebuild.h

## Purpose
`BackgroundRebuild.h` declares `BackgroundIndexRebuilder`, the policy object that decides when clangd's background index should rebuild and publish its serving index from accumulated file shards.

## Important APIs/data structures
`BackgroundIndexRebuilder` is constructed with a target `SwapIndex`, source `FileSymbols`, and worker-thread count. Public methods are `indexedTU`, `idle`, `startLoading`, `loadedShard`, `doneLoading`, and `shutdown`. Public thresholds are `TUsBeforeFirstBuild` and `TUsBeforeRebuild`. Private state tracks stop status, build versions, indexed-TU counters, loading sessions, loaded shards, and source/target pointers.

## Control flow
The object is notified about indexing and loading events. It rebuilds after initial coverage, after periodic TU counts, after disk shard loading completes, or when the queue becomes idle with stale source data. Multiple loading sessions can overlap and are coalesced before a rebuild decision.

## Dependencies
The header depends on `index/FileIndex.h`, `index/Index.h`, and standard size/concurrency declarations. It is exposed for testing even though it is an implementation detail of `BackgroundIndex`.

## Integration points
`BackgroundIndex` owns this object and calls it from worker tasks and queue idle callbacks. It publishes rebuilt indexes through the `SwapIndex` pointer and reads source slabs from `FileSymbols`.

## Risks
All methods are thread-safe internally, but callers must still provide valid `Target` and `Source` lifetimes. Incorrect event pairing for `startLoading`/`doneLoading` would corrupt loading state. Thresholds optimize freshness versus CPU and can affect perceived index availability.

## Test/build signals
The class is intentionally declared in a header so unit tests can drive event sequences directly. Tests should validate thresholds, coalescing of concurrent loads, idle behavior, and shutdown. Build signals include API compatibility with `SwapIndex` and `FileSymbols`.
