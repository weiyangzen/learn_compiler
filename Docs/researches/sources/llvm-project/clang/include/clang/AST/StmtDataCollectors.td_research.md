# Research: sources/llvm-project/clang/include/clang/AST/StmtDataCollectors.td

Source group: `group-004774-f7e56e24cdc0`
Grouped report: `Docs/researches/groups/group-004774-f7e56e24cdc0_research.md`

## `sources/llvm-project/clang/include/clang/AST/StmtDataCollectors.td`
- Purpose: declarative per-node data-collection rules, likely consumed by generated AST hashing/similarity/profiling code.
- Base behavior:
  - `Stmt` contributes statement class and macro-expansion stack for begin/end locations.
  - `Expr` contributes expression type.
- Notable node-specific data:
  - Calls/hash identity: `CallExpr` adds direct callee qualified name and printed template specialization args.
  - Name references: `DeclRefExpr`, `MemberExpr`, `GotoStmt`, `LabelStmt`, `AddrLabelExpr`.
  - Literal value capture: integer, floating, string, bool, character.
  - Structure-sensitive nodes: `LambdaExpr`, `DeclStmt`, `AsmStmt`, `AttributedStmt`, `GenericSelectionExpr`, `CXXFoldExpr`.
- Dependencies visible in snippets: `data_collection::getMacroStack`, `llvm::hash_value`, `raw_string_ostream`, many `Stmt`/`Expr` APIs.
- Integration role: this file encodes what the collector considers semantically meaningful for each node class, separate from full AST structural traversal.
- Risks:
  - String-based identity (`getQualifiedNameAsString`, template-arg printing, asm string generation) can be more presentation-sensitive than pointer-based profiling.
  - The chosen features are selective; omitted fields may cause distinct nodes to hash the same if the traversal layer does not compensate.
  - Macro stack inclusion intentionally differentiates macro-generated and non-macro-generated code.
- Study notes: compare these rules with `Stmt::Profile` / `ProcessODRHash` when investigating why two ASTs are considered equal, similar, or distinct.
