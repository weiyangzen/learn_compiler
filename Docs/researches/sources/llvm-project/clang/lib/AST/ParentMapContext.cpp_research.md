# Research: sources/llvm-project/clang/lib/AST/ParentMapContext.cpp

Source group: `group-004836-f3011c3e8c9a`
Grouped report: `Docs/researches/groups/group-004836-f3011c3e8c9a_research.md`

## `sources/llvm-project/clang/lib/AST/ParentMapContext.cpp`
- Purpose: provides the newer parent map that works for `DynTypedNode`, supports non-`Stmt` nodes, and allows multiple parents.
- Important symbols: `ParentMapContext::ParentMap`, `ParentVector`, `PointerParents`, `OtherParents`, `getParents`, `AscendIgnoreUnlessSpelledInSource`, and the `ASTVisitor` based on `RecursiveASTVisitor`.
- Traversal/configuration: the visitor opts into template instantiations and implicit code; pointer-identity nodes are stored compactly, while nodes without pointer identity use full `DynTypedNode` keys.
- Ignore-unless-spelled behavior: `getParents(..., TK_IgnoreUnlessSpelledInSource)` climbs through implicit wrappers (`ImplicitCastExpr`, `FullExpr`, `MaterializeTemporaryExpr`, `ParenExpr`, etc.) and has bespoke handling for rewritten binary operators, range-for desugarings, and lambda-generated declaration stacks.
- Integration role: this is the parent lookup layer expected by AST matchers and tooling that need robust ancestry across declarations, statements, type locations, nested name specifiers, attributes, and Objective-C protocol locs.
- Risks: memory ownership is manual (`DynTypedNode*` / `ParentVector*`); there is acknowledged duplicate-parent insertion for node kinds lacking memoization data; `matchParents` assumes single-parent chains for its special rewrites.
- Study notes: `getParents` lazily builds one whole-context map because ancestor queries can escape local subtrees; this is more general but heavier than `ParentMap.cpp`.
