# Research: sources/llvm-project/clang-tools-extra/clangd/index/FileIndex.cpp

## Purpose
Implements clangd's dynamic per-file index. It collects symbols, references, and relations from parsed ASTs or preambles, shards translation-unit index data by source URI, builds queryable indexes, and publishes them through `SwapIndex`.

## Important APIs/data structures
Key functions are `indexMainDecls()`, `indexHeaderSymbols()`, `FileSymbols::update()`, `FileSymbols::buildIndex()`, `FileIndex::updatePreamble()`, and `FileIndex::updateMain()`. `FileShardedIndex` partitions `IndexFileIn` into per-source shards using `FileShard` sets for symbols, refs, relations, and include graph nodes.

## Control flow
`indexSymbols()` configures `SymbolCollector` and Clang indexing options differently for main ASTs and preambles. Main files collect references and use light `MemIndex`; preambles collect macros/header symbols and use heavier `Dex`. `FileSymbols` snapshots slab pointers under a mutex, merges or deduplicates symbols, flattens refs into stable ranges, deduplicates relations, and creates the requested index. `FileIndex` guards publication with monotonically increasing versions to avoid stale asynchronous rebuilds overwriting newer results.

## Dependencies
Depends on `SymbolCollector`, `MemIndex`, `Merge`, `Serialization`, `dex::Dex`, AST/preprocessor APIs, include-cleaner pragma state, URI/path support, and `MemoryTree`.

## Integration points
Feeds clangd's live index for open files and preambles. `MergedIndex` combines `MainFileIndex` and `PreambleIndex`, while background/static index data can be passed through `IndexFileIn` and sharded by `FileShardedIndex`.

## Risks
Header symbols are stored as one version per header, so different preprocessor states can lose variants. Relation sharding stores edges in both subject and object shards to reduce race loss, but comments note remaining races for configuration-dependent TUs. `PickOne` duplicate handling trades accuracy for speed in preamble indexes.

## Test/build signals
Tests should cover main-file updates, preamble updates, stale version races, symbol merge reference counts, URI sharding, include graph subgraphs, and relation deduplication. Build signals include both light `MemIndex` and heavy `Dex` paths.
