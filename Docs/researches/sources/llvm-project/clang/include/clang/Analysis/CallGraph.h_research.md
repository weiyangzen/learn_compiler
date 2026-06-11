# Research: sources/llvm-project/clang/include/clang/Analysis/CallGraph.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/CallGraph.h`
- Purpose: AST-based call graph for functions/methods whose bodies or declarations are available in the current translation unit.
- Important symbols: `CallGraph` is a `DynamicRecursiveASTVisitor` that owns `CallGraphNode`s in a `DenseMap`; `Root` is a virtual external-entry node; `includeInGraph`/`includeCalleeInGraph` gate node creation; `addToCallGraph` traverses declarations; `CallGraphNode` stores a `Decl *` and `CallRecord`s of callees plus associated `Expr *`.
- Dependencies/integration: built from AST declarations, with LLVM graph traits for traversal/visualization; integrates with block literals via `addNodesForBlocks`.
- Risks/study notes: precision is intentionally limited to available TU information; function template definitions are skipped until instantiation; `CallRecord` equality/hash ignore the call-expression field, so multiple call sites to the same callee compare equal in dense containers.
