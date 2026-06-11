# Research: sources/llvm-project/clang/lib/Analysis/LifetimeSafety/Origins.cpp

Source group: `group-004847-b17de20714d4`
Grouped report: `Docs/researches/groups/group-004847-b17de20714d4_research.md`

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/Origins.cpp`
- Purpose: creates and manages per-decl/per-expr origin lists, including recursive origin shape for pointer/reference-like types and tracked record-like return types.
- Important symbols: `OriginManager::hasOrigins` decides which types/exprs participate; `getOrCreateList` shares origin lists across decl refs, `this`, member accesses, and glvalue wrappers; `buildListForType` recursively constructs nested origin levels; auxiliary visitors collect missing-origin stats and lifetime-annotated return types.
- Dependencies/integration/risk/study notes: central dependency for fact generation, stats, and annotation-driven tracking; many semantics hinge on origin sharing and GLValue wrapping rules, especially the extra outer origin for non-reference decl expressions; risks are incomplete type coverage, lambda-only record heuristics, and subtle aliasing behavior around references and temporaries.
