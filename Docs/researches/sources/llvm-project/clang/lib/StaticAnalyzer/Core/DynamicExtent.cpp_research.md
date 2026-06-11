# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/DynamicExtent.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/DynamicExtent.cpp`
- Purpose: tracks symbolic/dynamic object sizes in `ProgramState` and derives element counts and offset-adjusted extents.
- Important symbols:
  - `DynamicExtentMap` program-state map from `MemRegion*` to `DefinedOrUnknownSVal`.
  - Queries: `getDynamicExtent`, `getElementExtent`, `getDynamicElementCount`, `getDynamicExtentWithOffset`, `getDynamicElementCountWithOffset`.
  - Mutator: `setDynamicExtent`.
  - Liveness helper: `markAllDynamicExtentLive`.
- Dependencies: `MemRegion`, `ProgramState`, `SValBuilder`, `SymbolManager`, constant array type queries.
- Integration role: used by checkers/modeling code that reason about buffer sizes, especially for bounds and memory APIs.
- Risks:
  - zero-sized element types special-case to constant-array element count; odd/incomplete types may degrade to `UnknownVal`.
  - offset-aware extent only works for concrete region offsets; symbolic offsets return unknown.
- Study notes: extents are normalized via `StripCasts`, so region aliasing through casts intentionally shares size metadata.
