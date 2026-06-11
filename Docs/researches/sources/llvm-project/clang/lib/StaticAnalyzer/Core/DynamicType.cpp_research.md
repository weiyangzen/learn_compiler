# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/DynamicType.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/DynamicType.cpp`
- Purpose: stores and prints dynamic type / cast knowledge for regions and Objective-C class objects.
- Important symbols:
  - Program-state containers: `DynamicTypeMap`, `DynamicCastMap`, `DynamicClassObjectMap`, plus `CastSet`.
  - Queries: `getDynamicTypeInfo`, `getRawDynamicTypeInfo`, `getDynamicCastInfo`, `getClassObjectDynamicTypeInfo`.
  - Mutators: `setDynamicTypeInfo`, `setDynamicTypeAndCastInfo`, `setClassObjectDynamicTypeInfo`.
  - GC/liveness: `removeDeadTypes`, `removeDeadCasts`, `removeDeadClassObjectTypes`.
  - JSON dump path: `printDynamicTypeInfoJson` and supporting `printJson*` helpers.
- Dependencies: `ProgramState`, `MemRegion`, `SymExpr`, `JsonSupport`, LLVM streams.
- Integration role: supports devirtualization, cast reasoning, and debug/state visualization.
- Risks:
  - `unbox` strips pointers/references repeatedly before cast comparison, which is important but easy to misuse mentally.
  - `setDynamicTypeAndCastInfo` updates the dynamic type only on successful casts; failed casts still accumulate cast-history entries.
  - dead-entry pruning keys by liveness of region/symbol map keys, not by internal payload symbols.
- Study notes: `DynamicTypeInfo` is “most likely type”, not guaranteed exact type; callers must respect `canBeASubClass()`.
