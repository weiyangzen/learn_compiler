# Research: sources/llvm-project/clang/include/clang/Analysis/CloneDetection.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/CloneDetection.h`
- Purpose: declares AST clone-detection primitives for executable code, centered on statement sequences and clone-group constraints.
- Important symbols/configuration: `StmtSequence` abstracts either one `Stmt`, a contiguous subrange of a `CompoundStmt`, or empty; `CloneDetector` accumulates analyzed bodies and finds `CloneGroup`s by applying constraint objects; constraints include type-II hash/verify, minimum complexity/group size, largest-clone filtering, filename regex filtering, and variable-pattern matching.
- Dependencies/integration/risks/study notes: depends on `Stmt`/`Decl`/`VarDecl`/`ASTContext`, `SourceLocation`, and `llvm::Regex`; much behavior is policy-by-template (`constrain()` methods) rather than inheritance; correctness hinges on later verification after hash partitioning, representative-first assumptions in `MinComplexityConstraint`, and source-range/variable-order fidelity.
