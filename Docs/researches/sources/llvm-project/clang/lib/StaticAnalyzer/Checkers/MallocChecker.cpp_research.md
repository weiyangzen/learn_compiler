# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MallocChecker.cpp

Source group: `group-004994-1ef8691d7040`
Grouped report: `Docs/researches/groups/group-004994-1ef8691d7040_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MallocChecker.cpp`
- Purpose: core dynamic-memory modeling backend for Clang Static Analyzer. It tracks allocation, reallocation, deallocation, leak/use-after-free/double-free/mismatched-free states, and exposes multiple frontends (`MallocChecker`, `NewDeleteChecker`, `NewDeleteLeaksChecker`, `MismatchedDeallocatorChecker`, `InnerPointerChecker`, `TaintedAllocChecker`).
- Important symbols/state: `AllocationFamily`/`AllocationFamilyKind`, `RefState`, `RegionState` map, `ReallocPairs`, `ReallocSizeZeroSymbols`, `FreeReturnValue`; large `CallDescriptionMap`s route libc/C++/GLib/kernel allocation APIs to modeling callbacks; `MallocBugVisitor` and `NoMemOwnershipChangeVisitor` enrich diagnostics.
- Dependencies/integration: tightly coupled to path-sensitive engine APIs (`ProgramState`, `CheckerContext`, `CallEvent`, symbol/region modeling), taint API, ownership attributes, and `InnerPointerChecker.cpp` through exported `allocation_state::markReleased()` and `registerInnerPointerCheckerAux()`. Registration also exposes hidden modeling checker `unix.DynamicMemoryModeling`.
- Configuration/behavior: options `Optimistic` and `AddNoOwnershipChangeNotes` are read from analyzer options; hardcoded handling exists for `malloc`/`calloc`/`realloc`, `new`/`delete`, `alloca`, GLib allocators, BSD/Linux kernel zeroing flags, `getline/getdelim`, ObjC “NoCopy” ownership, and smart-pointer escape heuristics.
- Risks/study notes: this is a large monolithic checker with many heuristics and name-based allowlists; false-positive suppression depends on escape reasoning, region identity, and hardcoded API knowledge. For study, trace the main control flow through `evalCall()`, `checkPreCall()`, `checkPostCall()`, `checkPointerEscapeAux()`, `checkDeadSymbols()`, and the `MallocMemAux`/`FreeMemAux`/`ReallocMemAux` trio.
