# Research: sources/llvm-project/clang-tools-extra/clangd/index/BackgroundRebuild.cpp

## Purpose
`BackgroundRebuild.cpp` implements the policy for rebuilding the background index's serving `SymbolIndex` from accumulated `FileSymbols`. It balances freshness with avoiding excessive rebuild work.

## Important APIs/data structures
The file implements `BackgroundIndexRebuilder::enoughTUsToRebuild`, `indexedTU`, `idle`, `startLoading`, `loadedShard`, `doneLoading`, `shutdown`, and `maybeRebuild`. State includes versions, indexed-TU counters, loading counters, loaded-shard count, stop flag, and pointers to the target `SwapIndex` and source `FileSymbols`.

## Control flow
`indexedTU` increments the indexed-TU count and may rebuild after an initial threshold or every later threshold, unless loading or another build is active. `idle` rebuilds when any indexed TU has not yet been reflected. Loading sessions are paired; the final `doneLoading` rebuilds if shards were loaded or enough TUs accumulated. `maybeRebuild` checks policy under lock, builds a heavy merged index outside the lock, then publishes it only if its version is newer than the active version.

## Dependencies
The implementation depends on `BackgroundRebuild.h`, `FileIndex`, logging, tracing, standard concurrency headers, and `FileSymbols::buildIndex`.

## Integration points
`BackgroundIndex` calls these methods after loading shards, indexing TUs, and when the background queue goes idle. The rebuilder publishes new query data through `SwapIndex::reset`.

## Risks
Rebuilds can include more updates than the triggering event because source data is not externally locked during build, which the header says is acceptable. Concurrent rebuilds can finish out of order; version checks prevent older builds from replacing newer ones. Shutdown only prevents new rebuild starts; it does not cancel an in-progress build.

## Test/build signals
Tests should cover initial threshold, periodic threshold, idle rebuild, loading-session pairing, concurrent loading, version ordering, and shutdown behavior. Build signals come from `FileSymbols::buildIndex` and `SwapIndex::reset` compatibility.
