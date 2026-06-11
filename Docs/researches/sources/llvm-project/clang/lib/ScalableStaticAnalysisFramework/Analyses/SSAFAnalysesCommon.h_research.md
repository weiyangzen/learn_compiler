# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/SSAFAnalysesCommon.h

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/SSAFAnalysesCommon.h`
- Purpose: declares shared SSAF analysis helpers and small templates.
- Important symbols: `makeErrAtNode`, `makeSawButExpectedError`, `hasPtrOrArrType`, `findContributors`, `findMatchesIn`, `makeEntityNameErr`.
- Dependencies/integration: header-level glue between AST, LLVM JSON, and SSAF analysis implementations.
- Risks/study notes: `hasPtrOrArrType` checks canonical type with `isa<PointerType, ArrayType>` only, so higher-level analyses inherit that exact notion of pointer-like storage.
