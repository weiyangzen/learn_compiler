# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafetyTIL.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafetyTIL.h`
- Purpose: declares the thread-safety Typed Intermediate Language: a compact expression/CFG/SSA IR used to compare and manipulate capability-related expressions.
- Important symbols: `SExpr` is the arena-allocated base with opcode, instruction ID, and owning block; node families cover literals, variables, functions, applications, projections, memory ops, arithmetic ops, casts, pseudo-terms, and CFG terms (`SCFG`, `BasicBlock`, `Phi`, `Goto`, `Branch`, `Return`); `ValueType` models primitive literal kinds; canonicalization helpers are declared at the end.
- Dependencies/integration: depends on `ThreadSafetyUtil.h` for arena/array utilities and on Clang AST types for source-level attachment (`ValueDecl`, `CallExpr`, `Stmt`); traversal/comparison behavior is supplied by `ThreadSafetyTraverse.h`.
- Risks/study notes: the file is explicitly experimental; many nodes encode metadata in `Flags`; several comparisons for CFG structures are still TODO; visible bug risk: `Alloc::classof` checks `COP_Call` rather than `COP_Alloc`, which would misclassify nodes if used as shown.
