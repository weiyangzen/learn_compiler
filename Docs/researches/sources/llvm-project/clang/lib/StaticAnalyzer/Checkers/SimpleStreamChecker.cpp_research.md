# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/SimpleStreamChecker.cpp

Source group: `group-004996-5b37fecc518f`
Grouped report: `Docs/researches/groups/group-004996-5b37fecc518f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/SimpleStreamChecker.cpp`
- Purpose: tracks `fopen`/`fclose` usage to report double-closes and leaked file streams.
- Important symbols: `StreamState` (`Opened`/`Closed`), `StreamMap` program-state map, `checkPostCall()` for `fopen`, `checkPreCall()` for `fclose`, `checkDeadSymbols()` for leak detection, and `checkPointerEscape()` to stop tracking escaped handles.
- Dependencies: uses `CallDescription`, symbol liveness, and pointer-escape callbacks from the analyzer core.
- Integration role: classic resource-state checker with minimal modeling and no interprocedural ownership protocol beyond escape pruning.
- Risks: optimistic on escapes: once a file handle escapes, it is dropped from tracking unless the call is known harmless. This reduces false positives but can miss real leaks. Leak detection also assumes null return means `fopen` failed.
- Study notes: `guaranteedNotToCloseFile()` is conservative and system-header-based; this greatly affects whether handles survive opaque calls.
