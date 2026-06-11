# Research: sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/ASTOps.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/ASTOps.h`
- Purpose: collects AST utilities tailored to the flow-sensitive framework, especially around CFG-visible nodes, record initialization, traversal, and referenced-declaration discovery.
- Important symbols/configuration: `ignoreCFGOmittedNodes`, `FieldSet`, `getObjectFields`, `containsSameFields`, `RecordInitListHelper`, `AnalysisASTVisitor`, and `ReferencedDecls` with `getReferencedDecls` overloads.
- Dependencies/integration/risks/study notes: ties together AST node classes, `RecordStorageLocation::FieldToLoc`, and custom recursive traversal; `AnalysisASTVisitor` deliberately skips nested records/functions and unevaluated contexts while still handling `noexcept`; study this before `Environment::initialize()` because referenced fields/globals/locals/functions are seeded from these helpers.
