# Research: sources/llvm-project/clang/lib/Analysis/LiveVariables.cpp

Source group: `group-004847-b17de20714d4`
Grouped report: `Docs/researches/groups/group-004847-b17de20714d4_research.md`

## `sources/llvm-project/clang/lib/Analysis/LiveVariables.cpp`
- Purpose: classic source-level live-variable/live-expression analysis over Clang CFGs, independent of the newer flow-sensitive framework.
- Important symbols: `LiveVariablesImpl` stores block-begin/end and statement liveness maps; `TransferFunctions` walks statements backward, marking exprs/decls/bindings live or dead with special handling for assignments, conditionals, blocks, destructors, decompositions, and Objective-C constructs; `computeLiveness` runs a backward worklist until convergence.
- Dependencies/integration/risk/study notes: depends on `AnalysisDeclContext`, `CFG`, immutable-set factories, and source-level AST quirks; it includes many special cases to match CFG/Ast mismatches (`PseudoObjectExpr`, `ExprWithCleanups`, logical conditions, VLA sizes), so maintenance risk is semantic drift as CFG generation evolves; useful as a contrast with the lifetime subsystem’s fact-based analyses.
