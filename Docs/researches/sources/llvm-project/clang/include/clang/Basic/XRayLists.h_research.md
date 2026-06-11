# Research: sources/llvm-project/clang/include/clang/Basic/XRayLists.h

Source group: `group-004794-86250128c0b8`
Grouped report: `Docs/researches/groups/group-004794-86250128c0b8_research.md`

## `sources/llvm-project/clang/include/clang/Basic/XRayLists.h`
- Purpose: declares `XRayFunctionFilter`, which applies user-provided allow/deny/attribute lists to decide automatic XRay instrumentation.
- Important symbols/configuration: owns three `llvm::SpecialCaseList` instances (`AlwaysInstrument`, `NeverInstrument`, `AttrList`), exposes `ImbueAttribute` decisions, and can query by function name, file name/category, or `SourceLocation`.
- Dependencies/integration: depends on `SourceManager`, `SourceLocation`, `llvm::SpecialCaseList`, and path arrays; intended for source-driven instrumentation policy during semantic/codegen stages.
- Risks/study notes: header shows precedence-capable data sources but not conflict resolution details; callers should assume list ordering and category matching semantics live in the implementation.
