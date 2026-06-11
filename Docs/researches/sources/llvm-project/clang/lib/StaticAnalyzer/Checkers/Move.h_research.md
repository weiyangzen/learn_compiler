# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/Move.h

Source group: `group-004994-1ef8691d7040`
Grouped report: `Docs/researches/groups/group-004994-1ef8691d7040_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/Move.h`
- Purpose: tiny inter-checker API for querying whether a region is currently known to be moved-from.
- Important symbols: `move::isMovedFrom(ProgramStateRef, const MemRegion *)`.
- Dependencies/integration: header only exposes the query; implementation lives in `MoveChecker.cpp` via a program-state map.
- Risks/study notes: this is intentionally minimal. Any consumer depends on `MoveChecker`’s region-tracking semantics rather than a richer abstract state.
