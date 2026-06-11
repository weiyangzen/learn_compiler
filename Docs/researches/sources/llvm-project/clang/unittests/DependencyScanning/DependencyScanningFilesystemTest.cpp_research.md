# Research: sources/llvm-project/clang/unittests/DependencyScanning/DependencyScanningFilesystemTest.cpp

Source group: `group-006116-e8ecf8755225`
Grouped report: `Docs/researches/groups/group-006116-e8ecf8755225_research.md`

## `sources/llvm-project/clang/unittests/DependencyScanning/DependencyScanningFilesystemTest.cpp`
- Purpose: validates caching behavior of `DependencyScanningWorkerFilesystem` and stale-entry diagnosis in the shared cache.
- Important symbols: tests cover repeated `openFileForRead`/`getBuffer`, caching of `status`, `getRealPath`, `exists`, failure caching, invariant safety between `status` and `getRealPath`, and `DependencyScanningFilesystemSharedCache::getOutOfDateEntries`.
- Dependencies/integration: uses `InMemoryFileSystem` and `TracingFileSystem` to observe underlying filesystem calls; two worker filesystems sharing one cache verify cross-worker reuse.
- Risks/study notes: stale-cache tests intentionally show that negative results can persist after the underlying FS changes; diagnosis APIs are expected to catch this later. Directory size changes are explicitly ignored, which is an important cache-validation policy detail.
