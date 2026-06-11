# Research: sources/llvm-project/clang/include/clang/AST/ParentMapContext.h

Source group: `group-004773-942805d85e8c`
Grouped report: `Docs/researches/groups/group-004773-942805d85e8c_research.md`

## `sources/llvm-project/clang/include/clang/AST/ParentMapContext.h`
Generalized parent lookup context built on `DynTypedNode`, supporting non-`Stmt` nodes and multiple parents. Key pieces are `ParentMapContext`, RAII `TraversalKindScope`, and `DynTypedNodeList`, with lazy parent-map construction tied to `ASTContext`. Integration role is AST analysis tooling: traversal mode influences `traverseIgnored` and parent lookup semantics. Risks are called out in comments: first lookup is whole-AST `O(n)`, can force expensive AST loading, and templates may introduce multiple-parent complexity.
