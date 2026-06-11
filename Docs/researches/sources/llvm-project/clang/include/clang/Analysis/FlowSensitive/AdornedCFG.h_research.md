# Research: sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/AdornedCFG.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/AdornedCFG.h`
- Purpose: wraps a `CFG` with precomputed metadata required by the flow-sensitive engine.
- Important symbols/configuration: `internal::StmtToBlockMap` normalizes through `ignoreCFGOmittedNodes`; `AdornedCFG::build` has function- and statement-based entry points; metadata includes containing `Decl`, reachability bitvector, and a set of blocks containing expressions consumed in different blocks.
- Dependencies/integration/risks/study notes: depends on CFG construction, `ASTContext`, `ASTOps`, and LLVM `Expected`; this is the framework’s bridge from AST to iterative analysis; risk areas are templated/dependent functions being excluded and subtle full-expression splitting across blocks (`&&`, `||`, conditional operator, argument evaluation).
