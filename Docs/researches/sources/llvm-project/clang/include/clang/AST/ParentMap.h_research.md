# Research: sources/llvm-project/clang/include/clang/AST/ParentMap.h

Source group: `group-004773-942805d85e8c`
Grouped report: `Docs/researches/groups/group-004773-942805d85e8c_research.md`

## `sources/llvm-project/clang/include/clang/AST/ParentMap.h`
Legacy stmt-centric parent mapping API with opaque `void *Impl` storage. It supports full-tree population from a `Stmt*` root, manual parent patching, and convenience lookups that skip parentheses and casts, plus `isConsumedExpr`. The interface depends only on forward declarations here; implementation details are hidden. Study note: this is narrower than `ParentMapContext`, limited to `Stmt`/`Expr` and a single parent notion.
