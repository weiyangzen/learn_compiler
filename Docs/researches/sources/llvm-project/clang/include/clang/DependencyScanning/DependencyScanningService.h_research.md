# Research: sources/llvm-project/clang/include/clang/DependencyScanning/DependencyScanningService.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/DependencyScanning/DependencyScanningService.h`
- Purpose: packages long-lived dependency scanning configuration and shared state for multiple workers.
- Important symbols: `ScanningMode` selects full preprocessing vs directive scanning; `ScanningOptimizations` is a bitmask enum controlling argument rewriting (`HeaderSearch`, `SystemWarnings`, `VFS`, `Macros`, `IgnoreCWD`); `DependencyScanningServiceOptions` holds VFS factory, scan/report toggles, async behavior, build-session timestamp, and module-cache flushing policy.
- Dependencies/integration: owns `DependencyScanningFilesystemSharedCache` and `ModuleCacheEntries`; workers fetch both through `getSharedCache()` and `getModuleCacheEntries()`.
- Risks: `MakeVFS` and produced VFS must be thread-safe when workers or async module scans run concurrently; destructor flushes module cache conditionally, so lifetime of the service affects persistence behavior.
- Study notes: this is the main policy surface for dependency scanning; most behavior switches are centralized here rather than on individual workers.
