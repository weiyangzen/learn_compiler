# Research: sources/llvm-project/clang/lib/AST/ComputeDependence.cpp

Source group: `group-004826-9ba74e5a7bb1`
Grouped report: `Docs/researches/groups/group-004826-9ba74e5a7bb1_research.md`

## `sources/llvm-project/clang/lib/AST/ComputeDependence.cpp`

Purpose: computes `ExprDependence` flags for a large cross-section of expression AST nodes, encoding type/value/instantiation/unexpanded-pack/error dependence used by template semantics and recovery.

Important symbols/configuration:
- This file is a dense overload set of `clang::computeDependence(...)` for specific expression node types.
- Common helpers such as `toExprDependenceAsWritten`, `toExprDependenceForImpliedType`, `turnTypeToValueDependence`, and `turnValueToTypeDependence` are heavily used to translate type/template dependence into expression dependence.
- Special-case logic appears in nodes with tricky standard rules: `UnaryOperator` for address-of constant evaluation, `UnaryExprOrTypeTraitExpr` for `alignof`, `DeclRefExpr`, `MemberExpr`, `OverloadExpr`, `ConceptSpecializationExpr`, `PackIndexingExpr`, `RecoveryExpr`, and coroutine/lambda/template-dependent nodes.

Dependencies:
- Depends on most AST expression headers: `Expr`, `ExprCXX`, `ExprConcepts`, `ExprObjC`, `ExprOpenMP`, plus declaration metadata and dependence-flag utilities.
- Uses `ASTContext` and constant-evaluation APIs for some rules.

Integration role:
- Core semantic utility invoked when constructing or updating AST expressions so later template instantiation, diagnostics, and semantic analyses can rely on cached dependence bits.
- Encodes standard wording in executable form across many expression kinds.

Risks:
- This is specification-dense code; small flag mistakes can propagate widely into template parsing, overload resolution, and diagnostics.
- Many overloads intentionally mask or preserve only subsets of dependence bits; these transforms are subtle.
- Several comments mark nontrivial interpretation choices or implementation approximations.

Study notes:
- Group the functions by pattern: pure propagation, type-as-written plus subexpr, special standard rule, or recovery/error propagation.
- `DeclRefExpr`, `MemberExpr`, `OverloadExpr`, and pack-related nodes are high-value study points because they encode many template corner cases.
- Watch for cases where type dependence is intentionally stripped or converted into value dependence.
