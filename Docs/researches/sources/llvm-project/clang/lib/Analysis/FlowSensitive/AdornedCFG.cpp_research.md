# Research: sources/llvm-project/clang/lib/Analysis/FlowSensitive/AdornedCFG.cpp

Source group: `group-004845-9ffad46dea06`
Grouped report: `Docs/researches/groups/group-004845-9ffad46dea06_research.md`

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/AdornedCFG.cpp`
- Purpose: builds `AdornedCFG`, a CFG plus auxiliary indexing/metadata needed by flow-sensitive analyses.
- Important symbols: `buildStmtToBasicBlockMap()` maps statements and certain terminators/conditions to blocks; `findReachableBlocks()` performs reachability from `ENTRY`; `buildContainsExprConsumedInDifferentBlock()` marks blocks containing child expressions evaluated in other blocks; `AdornedCFG::build()` validates input and constructs a CFG with rich `BuildOptions`.
- Configuration: `CFG::BuildOptions` enable pruning false edges, implicit/temporary destructors, initializers, default-init exprs, lifetime info, parameter lifetimes, and `setAllAlwaysAdd()` so subexpressions are always materialized into CFG blocks.
- Dependencies and integration: depends on `CFG`, `ASTContext`, `FunctionDecl`, `llvm::Expected`, bitvectors, dense maps/sets; used by the broader dataflow context as the canonical analyzed CFG form.
- Risks: only supports non-ObjC C++; rejects templated declarations outright; statement-to-block association depends on special-case ordering for terminators and conditions.
- Study notes: the important output is not just the CFG, but the extra maps that let transfer functions reason about statement placement and cross-block expression consumption.
