# Research: sources/llvm-project/flang/lib/Semantics/check-arithmeticif.cpp

## Purpose
`check-arithmeticif.cpp` validates the expression in legacy arithmetic IF statements using Fortran 2008-era constraints, while noting that arithmetic IF was removed in Fortran 2018.

## Important APIs/data structures
The file defines helper `bool IsNumericExpr(const SomeExpr &expr)` and implements `ArithmeticIfStmtChecker::Leave(const parser::ArithmeticIfStmt &)`. It uses resolved `SomeExpr` data attached to the parsed expression.

## Control flow
On leaving an `ArithmeticIfStmt`, the checker retrieves the parsed expression and resolved expression. It diagnoses array-valued expressions, complex expressions, unsigned expressions, and nonnumeric expressions. Label checking is left to `resolve-labels`, with a TODO questioning whether branch-target scope should also be verified here.

## Dependencies
The file depends on `check-arithmeticif.h`, parser messages and parse-tree definitions, and semantic tools such as `GetExpr` and `ExprHasTypeCategory`.

## Integration points
`ArithmeticIfStmtChecker` is a semantic traversal checker. It assumes expression analysis has already attached type/rank information. Label resolution is handled by a separate semantic pass.

## Risks
The checker only validates expression type/rank and trusts label resolution. If label branch-target constraints are not fully enforced elsewhere, invalid arithmetic IF labels could pass. Because the construct is deleted in newer standards, diagnostics may also depend on feature gating outside this file.

## Test/build signals
Tests should cover scalar numeric arithmetic IF expressions, array expressions, complex expressions, unsigned expressions, nonnumeric expressions, and invalid labels in the separate label-resolution tests. Build signal is compilation into `FortranSemantics`.
