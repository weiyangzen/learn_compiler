# Research: sources/llvm-project/clang/include/clang/AST/EvaluatedExprVisitor.h

Source group: `group-004769-aea620a4fe91`
Grouped report: `Docs/researches/groups/group-004769-aea620a4fe91_research.md`

## `sources/llvm-project/clang/include/clang/AST/EvaluatedExprVisitor.h`
- Purpose: statement visitor that walks only potentially evaluated subexpressions of a potentially evaluated expression.
- Important symbols:
  - `EvaluatedExprVisitorBase<Ptr, ImplClass>` deriving from `StmtVisitorBase`.
  - `shouldVisitDiscardedStmt()`: policy hook for `constexpr if` discarded branches, defaulting to `true`.
  - Specialized visit methods for evaluation-sensitive nodes: `VisitMemberExpr`, `VisitChooseExpr`, `VisitGenericSelectionExpr`, `VisitDesignatedInitExpr`, `VisitCXXTypeidExpr`, `VisitCallExpr`, `VisitLambdaExpr`, `VisitIfStmt`, plus the base `VisitStmt`.
  - `EvaluatedExprVisitor` and `ConstEvaluatedExprVisitor` wrappers.
- Dependencies/configuration:
  - Depends on `DeclCXX`, `Expr`, `ExprCXX`, and `StmtVisitor`.
  - Uses `ASTContext` because evaluation rules such as `isUnevaluatedBuiltinCall(Context)` and `getNondiscardedCase(Context)` need semantic context.
- Integration role:
  - Encodes evaluation semantics directly into traversal so clients analyzing side effects, odr-use, constexpr reachability, or value-dependent evaluation can avoid false positives from unevaluated operands.
  - The fallback `VisitStmt` still recursively traverses ordinary children, but only after node-specific pruning rules are applied.
- Risks / sharp edges:
  - “Potentially evaluated” is context-sensitive; this visitor intentionally skips many syntactic subexpressions, so it is unsuitable for full-tree analyses.
  - `shouldVisitDiscardedStmt()` defaults to visiting discarded `constexpr if` branches; clients must override if they want only the active branch.
  - `VisitChooseExpr` and `VisitGenericSelectionExpr` explicitly bail out on dependent conditions/results, so analyses over templates may need a different strategy.
  - `VisitLambdaExpr` visits capture initializers but not the body, which is correct for the stated goal but easy to overlook.
- Study notes:
  - This header is a good example of Clang baking semantic language rules into traversal helpers instead of leaving every client to reimplement them.
  - The overridden node list is small; the important thing is why each case diverges from generic child traversal.
