# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ErrnoChecker.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ErrnoChecker.cpp`
- Purpose: validates usage protocol for `errno`, especially reads when the value may be undefined and overwrites/calls before a required check occurs.
- Important symbols: checker hooks are `check::Location`, `check::PreCall`, `check::RegionChanges`; option `AllowErrnoReadOutsideConditions`; bug types `BT_InvalidErrnoRead` and `BT_ErrnoNotChecked`.
- Dependencies: local `ErrnoModeling.h` provides `getErrnoLoc()`, `getErrnoState()`, `setErrnoState()`, `clearErrnoState()`, and state enum values like `MustBeChecked`, `MustNotBeChecked`, `Irrelevant`. Also uses `ParentMapContext` to detect condition expressions.
- Integration role: on loads/stores of the modeled errno location, it enforces state transitions and diagnostics; before extern C global system-header calls, it warns if errno should have been checked first; on region invalidation, it clears errno state when the tracked region or its memory space is invalidated.
- Risks: protocol accuracy depends on `ErrnoModeling` and on heuristics that treat almost any system function as potentially changing `errno`. Condition detection walks only the first parent chain and intentionally stops at `CallExpr`, so odd AST shapes may escape the heuristic.
- Study notes: if `AllowErrnoReadOutsideConditions` is true, undefined-read warnings are limited to condition contexts; “not checked” bugs can be attributed either to a direct overwrite or to a specific upcoming function call.
