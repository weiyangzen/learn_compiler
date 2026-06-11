# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/BlockCounter.cpp

Source group: `group-005000-95efab13f0d4`
Grouped report: `Docs/researches/groups/group-005000-95efab13f0d4_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/BlockCounter.cpp`

Purpose: implements the persistent per-path block-visit counter used by the static analyzer core to cap or reason about revisits while exploring CFG paths. The state is keyed by `(StackFrame*, BlockID)`, so the same CFG block is counted separately per inlined call frame.

Important symbols/configuration:
- `CountKey`: packs `const StackFrame *CallSite` and `unsigned BlockID`; defines `==`, `<`, and `Profile()` for map/set/folding compatibility.
- `CountMap = llvm::ImmutableMap<CountKey, unsigned>`: immutable/persistent storage, suitable for analyzer path forking.
- `GetMap(void *D)` / `GetFactory(void *F)`: raw-pointer shims around opaque storage in `BlockCounter` and `BlockCounter::Factory`.
- `BlockCounter::getNumVisited(...)`: lookup with zero default.
- `BlockCounter::Factory::IncrementCount(...)`: functional update returning a new `BlockCounter`.
- `BlockCounter::Factory::GetEmptyCounter()`: initial empty persistent map.

Dependencies and integration role:
- Depends on `BlockCounter.h`, `llvm::ImmutableMap`, `llvm::BumpPtrAllocator`, and analyzer `StackFrame`.
- Integrates with path-sensitive exploration machinery: callers can cheaply clone counters along divergent paths without mutable shared state.

Risks:
- Uses raw `void *` storage and `static_cast`, so type/lifetime discipline depends on the surrounding API.
- Keying by `StackFrame *` assumes pointer identity is stable and semantically correct for path separation.
- No overflow guard on visit counts; practically unlikely, but the increment is unchecked.

Study notes:
- This is a minimal persistent-state adapter pattern common in the analyzer: opaque storage in headers, concrete immutable map in the `.cpp`.
- Good file to read first for understanding how analyzer path metadata stays cheap across graph branching.
