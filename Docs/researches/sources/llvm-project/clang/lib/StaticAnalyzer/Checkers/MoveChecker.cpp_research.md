# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MoveChecker.cpp

Source group: `group-004994-1ef8691d7040`
Grouped report: `Docs/researches/groups/group-004994-1ef8691d7040_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MoveChecker.cpp`
- Purpose: path-sensitive use-after-move checker for C++ objects, covering method calls, copies, repeated moves, and smart-pointer dereference after move.
- Important symbols/state: `TrackedRegionMap` stores `RegionState` (`Moved`/`Reported`); `AggressivenessKind` is configured from checker option `WarnOn`; `classifyObject()` separates local objects, known STL-safe classes, STL smart pointers, and generic STL-unsafe classes; `modelUse()` and `MovedBugVisitor` drive reporting.
- Dependencies/integration: hooks `PreCall`, `PostCall`, `DeadSymbols`, and `RegionChanges`; defines the `move::isMovedFrom()` API; relies on AST class/method inspection, region invalidation, and stack-frame context to suppress warnings in move-safe contexts and reset-like methods.
- Risks/study notes: much of the behavior is heuristic and name-based (`shared_ptr`, `optional`, `reset`, `clear`, etc.). Precision depends on correct region invalidation and object classification; aggressive mode can widen false positives, while default mode intentionally limits coverage.
