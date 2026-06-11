# Research: sources/llvm-project/clang/lib/DependencyScanning/DependencyScanningFilesystem.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/DependencyScanning/DependencyScanningFilesystem.cpp`
- Purpose: Implements the dependency-scanning VFS layer with local + shared caches for file status, file contents, real paths, and scanned dependency-directive tokens.
- Important symbols/config: `DependencyScanningWorkerFilesystem::readFile`, `ensureDirectiveTokensArePopulated`, `DependencyScanningFilesystemSharedCache` shard logic, `computeAndStoreResult`, `getOrCreateFileSystemEntry`, `DepScanFile`, `tryGetFilenameForLookup`. Cache keys are absolute GNU-style paths and file `UniqueID`s.
- Dependencies: Wraps an underlying `llvm::vfs::FileSystem` via `ProxyFileSystem`, uses `scanSourceForDependencyDirectives`, `MemoryBuffer`, `hardware_concurrency`, path APIs, and mutexes/atomics for cache coordination.
- Integration role: This filesystem is the scanner’s performance backbone. It deduplicates repeated path/status/content lookups across workers and exposes pre-tokenized dependency directives for directive-only scanning mode.
- Risks: Manual double-checked locking around `DepDirectives` requires the final atomic store ordering to remain last; cache invalidation is intentionally incomplete, especially for “previously missing file now exists” and size-change cases; relative-path normalization depends on a valid absolute CWD snapshot.
- Study notes: The filename-vs-UID split matters: one physical file can be reached by multiple paths, but content caching converges via `UniqueID`. `getOutOfDateEntries` shows what cache staleness the system can currently detect.
