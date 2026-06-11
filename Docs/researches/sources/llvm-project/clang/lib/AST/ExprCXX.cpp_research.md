# Research: sources/llvm-project/clang/lib/AST/ExprCXX.cpp

Source group: `group-004831-300a45c6427b`
Grouped report: `Docs/researches/groups/group-004831-300a45c6427b_research.md`

## `sources/llvm-project/clang/lib/AST/ExprCXX.cpp`
Implements a large share of Clang’s C++ expression AST node behavior: semantic helpers, source-range computation, dependence tracking, and arena-backed creation/deserialization for expression subclasses declared in `ExprCXX.h`. The dominant pattern is `Create` / `CreateEmpty` plus `ASTContext::Allocate` and trailing-object packing, which is ABI/storage-critical for AST serialization and memory layout.

Important symbols/configuration include `CXXRewrittenBinaryOperator::getDecomposedForm()` for normalizing rewritten comparisons, `CXXTypeidExpr` helpers for evaluated-ness/null-check semantics, `CXXNewExpr::shouldNullCheckAllocation()` using `LangOpts.CheckNew` and `ReturnsNonNullAttr`, `OverloadExpr` / `UnresolvedLookupExpr` / `UnresolvedMemberExpr` constructors for dependent lookup state, and the many cast / call / construction node factories. `computeDependence(this, ...)` is repeatedly applied to keep template/value-instantiation flags correct. Dependencies are core AST types (`Expr`, `Decl*`, `Type*`, `TemplateBase`, `NestedNameSpecifier`), source-location machinery, and LLVM support utilities like `ArrayRef`, `uninitialized_copy`, and `llvm_unreachable`.

Integration role: this file is a central implementation layer between parsing/sema-produced semantic facts and the persistent AST representation consumed by later semantic analysis, constant evaluation, serialization, and codegen. Risks are concentrated in hand-packed trailing storage, bitfield state (`*Bits` structs), and subtle normalization rules such as reversed rewritten operators, dynamic-cast nullability, lambda body lazy init, and default-arg/default-init rewritten expressions. Study notes: read it as families of nodes rather than linearly; the recurring invariants are source-range recovery, value/dependence propagation, and exact storage sizing.
