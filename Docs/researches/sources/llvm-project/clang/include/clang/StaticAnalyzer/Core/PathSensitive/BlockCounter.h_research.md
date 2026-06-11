# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/BlockCounter.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/BlockCounter.h`
Purpose: opaque ADT for counting CFG block visits along a symbolic path. The public surface is minimal: `BlockCounter::getNumVisited()` plus `Factory::{GetEmptyCounter, IncrementCount}` backed by allocator-owned hidden data. Integration role is loop/recursion throttling in `CoreEngine` worklists; study note: representation is intentionally erased (`void *`), so semantics must be understood from users like `CoreEngine` rather than this header.
