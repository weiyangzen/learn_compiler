# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/LibraryScanner.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/LibraryScanner.h`
Purpose: provides the lower-level machinery for canonicalizing paths, validating shared libraries, resolving dylib search paths, scanning base directories, and extracting dependencies. Important symbols/config: `LibraryPathCache`, `PathResolver`, `DylibSubstitutor`, `ObjectFileLoader`, `DylibPathValidator`, `DylibResolver`, `LibraryScanHelper`, and `LibraryScanner::LibraryDepsInfo`. Dependencies/integration: this underpins `LibraryResolver`, touching filesystem behavior, object loading, and platform-specific symlink/realpath details. Risks/study notes: path caches mix correctness and performance concerns, recursion/symlink handling is bounded by `symloopLevel`, and the `ObjectFileLoader` constructor appears to `consumeError(std::move(Err))` before assigning the new error, which is unusual and worth verifying.
