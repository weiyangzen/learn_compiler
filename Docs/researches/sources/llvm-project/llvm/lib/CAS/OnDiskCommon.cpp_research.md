# Research: sources/llvm-project/llvm/lib/CAS/OnDiskCommon.cpp

Source group: `group-006267-c8e06fb66885`
Grouped report: `Docs/researches/groups/group-006267-c8e06fb66885_research.md`

## `sources/llvm-project/llvm/lib/CAS/OnDiskCommon.cpp`
- Purpose: provides shared on-disk CAS utilities: environment-configured mapping size override, thread-safe file locking, preallocation, boot-time lookup, tmp-file helpers, and filesystem heuristics.
- Important symbols: `getOverriddenMaxMappingSize()`, `setMaxMappingSize()`, `lockFileThreadSafe()`, `unlockFileThreadSafe()`, `tryLockFileThreadSafe()`, `preallocateFileTail()`, `useSmallMappingSize()`, `getBootTime()`, and `UniqueTempFile`.
- Dependencies/integration: abstracted by higher-level on-disk components for locking and file-copy/rename behavior; behavior is platform-specific across Unix, macOS, Linux, and Windows.
- Risks: fallback behavior on unsupported platforms/filesystems can reduce guarantees, especially around locking availability and preallocation. The mapping-size override is process-global mutable state.
- Study notes: this file is where most portability policy lives for the CAS storage layer.
