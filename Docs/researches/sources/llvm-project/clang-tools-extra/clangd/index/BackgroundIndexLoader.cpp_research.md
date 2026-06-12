# Research: sources/llvm-project/clang-tools-extra/clangd/index/BackgroundIndexLoader.cpp

## Purpose
`BackgroundIndexLoader.cpp` loads persisted background-index shards for translation units and their dependency graph. It reconstructs enough metadata for `BackgroundIndex` to accept cached data and decide which dependencies may need reindexing.

## Important APIs/data structures
Private `BackgroundIndexLoader` owns a `StringMap<LoadedShard>` cache and a reference to `BackgroundIndexStorage::Factory`. Its key methods are `load`, `loadShard`, and `takeResult`. The public function is `loadIndexShards`.

## Control flow
For each main file, `load` performs breadth-first traversal starting at the TU. `loadShard` returns cached results when available, otherwise asks the storage factory to load a shard. If a shard has sources, URI keys are resolved to absolute paths; non-main-file sources become dependency edges, and the source matching the shard path supplies digest, reference-count, and error metadata. `takeResult` moves all cached loaded shards into a vector.

## Dependencies
The file depends on `BackgroundIndexLoader.h`, global compilation database declarations, background storage, logging, paths, LLVM string maps/path helpers, and URI resolution through the included background/index facilities.

## Integration points
`BackgroundIndex::loadProject` calls `loadIndexShards` before scheduling stale TUs for indexing. The loader talks only to `BackgroundIndexStorage::Factory`, so it supports disk or custom storage without knowing storage details.

## Risks
Invalid or unresolved source URIs are logged and skipped, which can break dependency traversal. Missing or malformed shards produce `LoadedShard` entries with null `Shard`. The implementation asserts that loaded shards provide a non-zero digest for their own source. The `GlobalCompilationDatabase` parameter is currently unused in the visible implementation, which may indicate future or historical design drift.

## Test/build signals
Tests should cover dependency traversal, duplicate shard caching, missing shards, malformed source URIs, metadata extraction, and integration with background index staleness checks. Build signals come from `LoadedShard` layout and serialization source graph compatibility.
