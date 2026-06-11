# Research: sources/llvm-project/clang/lib/DependencyScanning/DependencyScanningWorker.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/DependencyScanning/DependencyScanningWorker.cpp`
- Purpose: Per-worker setup and execution wrapper around the scanner action.
- Important symbols/config: `DependencyScanningWorker` constructor registers `ObjectFilePCHContainerReader` and `RawPCHContainerWriter`, optionally wraps the base FS in `TracingFileSystem`, builds `DepFS`, and `computeDependencies()` loops over driver command lines.
- Dependencies: `DependencyScanningAction`, `createCompilerInvocation`, Clang PCH container ops, LLVM VFS overlay/tracing.
- Integration role: Bridges external scan requests into one reusable worker instance. It chooses the effective VFS, forwards non-`-cc1` commands directly to the dependency consumer, and executes the scanner for actual clang jobs.
- Risks: Assumes command line shape (`Cmd[1] == "-cc1"`); effective CWD is applied to the shared scanning FS wrapper, so worker reuse must tolerate per-request directory changes.
- Study notes: This is the easiest entry point for understanding request handling before dropping into `DependencyScanningAction::runInvocation`.
