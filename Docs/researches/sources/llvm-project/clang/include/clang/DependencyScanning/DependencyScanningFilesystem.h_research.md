# Research: sources/llvm-project/clang/include/clang/DependencyScanning/DependencyScanningFilesystem.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/DependencyScanning/DependencyScanningFilesystem.h`
- Purpose: declares the dependency-scanning VFS stack: shared/local caches, cached file entries, and `DependencyScanningWorkerFilesystem`, a `llvm::vfs::ProxyFileSystem` specialized for repeated `stat/open/getRealPath` during scans.
- Important symbols: `CachedFileContents` owns original `MemoryBuffer` plus lazily published directive data via `std::atomic<const std::optional<DependencyDirectivesTy> *>`; `CachedFileSystemEntry` models file, directory, or error; `DependencyScanningFilesystemSharedCache` shards caches by filename/UID; `EntryRef` rematerializes path-specific `Status`; worker FS exposes `getOrCreateFileSystemEntry`, `ensureDirectiveTokensArePopulated`, `getDirectiveTokens`.
- Dependencies/integration: tied to `clang::dependency_directives_scan`, LLVM VFS/status/unique IDs, and used by dependency-scanning workers to reuse file contents and preprocessor-directive scans across threads.
- Risks: explicit lifetime management around raw pointers and `delete DepDirectives.load()` is delicate; thread safety depends on shard locks plus `ValueLock`; comments state worker FS is not thread-safe per instance, so callers must avoid cross-thread reuse.
- Study notes: focus on cache keying split between absolute filename lookup and UID-based deduplication, and on why `Status` names are cleared then reconstructed by `EntryRef`.
