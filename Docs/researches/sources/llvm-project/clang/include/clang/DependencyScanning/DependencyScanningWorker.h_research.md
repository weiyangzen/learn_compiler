# Research: sources/llvm-project/clang/include/clang/DependencyScanning/DependencyScanningWorker.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/DependencyScanning/DependencyScanningWorker.h`
- Purpose: declares a per-thread dependency scanning worker that drives scans over one or more frontend command lines.
- Important symbols: `computeDependencies(...)` is the main operation; `makeEffectiveVFS(...)` overlays optional in-memory input FS on top of the caching dependency-scanning FS; `getTracingVFS()` exposes optional access tracing.
- Dependencies/integration: holds a reference to `DependencyScanningService`, shared `PCHContainerOperations`, worker-local `DependencyScanningWorkerFilesystem`, and optional `llvm::vfs::TracingFileSystem`.
- Risks: service must outlive the worker; behavior and thread safety depend on service options and the provided overlay VFS; implementation details for diagnostics and multi-command execution are elsewhere.
- Study notes: this is the execution shell around the filesystem/service APIs, not the dependency graph logic itself.
