# Research: sources/llvm-project/clang-tools-extra/clangd/index/BackgroundIndexLoader.h

## Purpose
`BackgroundIndexLoader.h` declares the shard-loading API used by clangd's background index. It defines the loaded-shard metadata needed to restore cached index contents and understand source-file freshness.

## Important APIs/data structures
`LoadedShard` contains `AbsolutePath`, `Digest`, `CountReferences`, `HadErrors`, `DependentTU`, and `std::unique_ptr<IndexFileIn> Shard`. The public function `loadIndexShards` accepts main files, a `BackgroundIndexStorage::Factory`, and a `GlobalCompilationDatabase`.

## Control flow
The header defines the contract: callers pass absolute main-file paths and storage access; the implementation returns one `LoadedShard` per discovered source shard, including null shard pointers when storage could not supply usable data.

## Dependencies
It depends on `index/Background.h` for storage and index types, path support, LLVM arrays, memory, and vectors. This means the loader is closely coupled to the background index declaration.

## Integration points
`BackgroundIndex::loadProject` consumes `LoadedShard` vectors to repopulate `FileSymbols`, update shard version tracking, and schedule stale dependent TUs.

## Risks
`LoadedShard::DependentTU` must identify a TU capable of refreshing a stale dependency; if missing or wrong, reindex scheduling degrades. `CountReferences` controls whether refs affect symbol reference counts, so incorrect metadata can skew ranking. Null `Shard` entries must be handled by consumers.

## Test/build signals
Tests should validate field population and consumer behavior for valid, stale, missing, and error-marked shards. Build signals include compatibility with `IndexFileIn`, `FileDigest`, and background storage APIs.
