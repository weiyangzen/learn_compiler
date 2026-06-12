# Research: sources/llvm-project/clang-tools-extra/clangd/index/BackgroundIndexStorage.cpp

## Purpose
`BackgroundIndexStorage.cpp` implements disk-backed and null storage for background-index shards and exposes a factory manager that chooses storage directories by project.

## Important APIs/data structures
Private `getShardPathFromFilePath` maps a shard root and source path to a filename containing the original basename plus a digest of the path. `DiskBackedIndexStorage` implements `loadShard` and `storeShard` using index serialization files. `NullStorage` accepts stores without persistence. `DiskBackedIndexStorageManager` caches storage instances per storage directory and implements the `BackgroundIndexStorage::Factory` callable.

## Control flow
Disk storage construction creates the shard directory and writes a `.gitignore` that ignores all generated files. Loading computes the shard path, reads a memory buffer, deserializes it with `readIndexFile`, and returns null on failure. Storing writes serialized `IndexFileOut` to the computed path. The manager checks project info for a source root, otherwise uses a user cache fallback, then returns a cached storage instance for that directory.

## Dependencies
The file depends on the global compilation database project info type, background storage declarations, logging, paths, LLVM filesystem/memory buffer/path/output/error utilities, and index serialization functions.

## Integration points
`BackgroundIndexStorage::createDiskBackedStorageFactory` is used by background indexing setup to persist shards under `$SOURCE_ROOT/.cache/clangd/index/` or a fallback cache directory. `BackgroundIndex` and `BackgroundIndexLoader` use the returned factory for stores and loads.

## Risks
Directory creation failures are logged but do not throw, so later writes may silently fail through returned errors. Path digesting avoids basename collisions but makes shard names opaque. If no cache directory or project directory is available, `NullStorage` means indexing is memory-only. Corrupt shard files are logged and ignored.

## Test/build signals
Tests should cover shard path uniqueness, directory creation, `.gitignore` writing, successful round-trip serialization, corrupt/missing shard handling, project-root selection, fallback cache behavior, and null storage. Build signals come from serialization operator compatibility and LLVM filesystem APIs.
