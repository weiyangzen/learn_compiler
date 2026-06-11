# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/SmartPtrModeling.cpp

Source group: `group-004996-5b37fecc518f`
Grouped report: `Docs/researches/groups/group-004996-5b37fecc518f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/SmartPtrModeling.cpp`
- Purpose: path-sensitive model for `std::unique_ptr`, `std::shared_ptr`, and `std::weak_ptr` behaviors relevant to nullness and value propagation.
- Important symbols: `TrackedRegionMap` maps smart-pointer regions to inner raw-pointer `SVal`s. Core handlers model constructors, move construction/assignment, `reset`, `release`, `swap`, `get`, bool conversion, comparison operators, `std::swap`, `std::make_unique*`, and ostream insertion.
- Configuration: `ModelSmartPtrDereference` controls whether null-dereference-oriented modeling is enabled; it is read from checker options at registration.
- Dependencies: coupled to move-state support from `Move.h`, analyzer region invalidation/liveness, and comparison/call description machinery.
- Integration role: foundational smart-pointer semantics provider. It preserves symbolic pointer identity across smart-pointer operations so null checks, dereference checks, and comparisons remain precise.
- Risks: modeling is selective and stateful. Unhandled methods can invalidate precision; some TODOs note missing raw-pointer handoff to `MallocChecker`, limited visitor explanations, and partial moved-from handling. `handleReset()` assumes pointer-typed arg 0, matching the visible API paths only.
- Study notes: `retrieveOrConjureInnerPtrVal()`, `handleBoolConversion()`, and `updateMovedSmartPointers()` are the core state-transition routines; `checkLiveSymbols()` is necessary so tracked inner symbols are not garbage-collected prematurely.
