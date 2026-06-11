# Research: sources/llvm-project/clang/lib/AST/ParentMap.cpp

Source group: `group-004836-f3011c3e8c9a`
Grouped report: `Docs/researches/groups/group-004836-f3011c3e8c9a_research.md`

## `sources/llvm-project/clang/lib/AST/ParentMap.cpp`
- Purpose: builds the legacy `Stmt* -> Stmt*` parent map for AST statements with a single parent per node.
- Important symbols: `BuildParentMap`, `ParentMap::getParent`, `getParentIgnoreParens`, `getParentIgnoreParenCasts`, `getParentIgnoreParenImpCasts`, `getOuterParenParent`, and `isConsumedExpr`.
- Special traversal cases: `PseudoObjectExpr` maps syntactic and semantic forms differently; `BinaryConditionalOperator` treats opaque/common subexpressions carefully; `OpaqueValueExpr` gets custom handling; `CapturedStmt` walks both generic children and `getCapturedStmt()`.
- Integration role: used by older AST analyses that want fast single-parent lookups and coarse expression-consumption checks instead of the more general `ParentMapContext`.
- Risks: the `OpaqueValueExpr` comment explicitly says the model is not fully correct for shared OVEs; the structure cannot represent multiple parents; `setParent` uses `insert`, so it will not overwrite an existing mapping.
- Study notes: `isConsumedExpr` is a lightweight semantic heuristic, not a full dataflow analysis; it strips parens/casts/full-expr wrappers, then decides consumption from the enclosing statement class.
