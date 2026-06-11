# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/SSAFAnalysesCommon.cpp

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/SSAFAnalysesCommon.cpp`
- Purpose: shared utilities for JSON diagnostics plus AST traversal helpers to find SSAF “contributors” and scan facts within each contributor.
- Important symbols: `describeJSONValue` overloads, `ContributorFinder`, `ContributorFactFinder`, `findContributors`, `findMatchesIn`, `makeEntityNameErr`.
- Dependencies/integration: uses `DynamicRecursiveASTVisitor`, `DynTypedNode`, AST decl/stmt classes, and is reused by pointer-flow and unsafe-buffer extractors.
- Risks/study notes: contributor scanning intentionally skips nested callable/record descendants to avoid double-accounting, and skips lambda internals with a TODO about missing capture-flow edges.
