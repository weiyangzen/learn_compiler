# Research: sources/llvm-project/flang/lib/Semantics/check-select-rank.cpp

## Purpose
This file implements semantic checks for Fortran `SELECT RANK` constructs. It verifies that the selector is an assumed-rank array variable, validates `RANK` case selectors, prevents duplicate rank cases, and enforces the restriction on `RANK (*)` with pointer or allocatable selectors.

## Important APIs/data structures
`SelectRankConstructChecker::Leave(const parser::SelectRankConstruct &)` is the main visitor. `GetExprFromSelector(const parser::Selector &)` extracts an analyzed expression from either selector variant. The checker uses `parser::SelectRankStmt`, `parser::SelectRankCaseStmt`, `parser::Default`, `parser::Star`, and `parser::ScalarIntConstantExpr`.

The core state while checking cases is `saveSelSymbol` for the selector symbol, boolean flags for seen `DEFAULT` and `*` cases, previous source locations for attachments, and `caseForRank[common::maxRank + 1]` for duplicate integer rank values.

## Control flow
The checker first extracts the `select-rank-stmt` and its selector from the construct tuple. If the selector expression unwraps to a whole symbol, it verifies `IsAssumedRank`; otherwise it emits an error at the selector location. A valid assumed-rank symbol is retained for later pointer/allocatable checks.

It then iterates over all rank cases. `DEFAULT` and `*` cases are tracked with single-use flags and attach the first use to duplicate diagnostics. Integer rank values are evaluated with `GetIntValue()`, checked against `0..common::maxRank`, and tracked by value to reject duplicates.

## Dependencies
The implementation depends on parser tuple layouts, `common::visit` visitors, semantic tools such as `IsAssumedRank()` and `IsAllocatableOrPointer()`, evaluate unwrapping through `evaluate::UnwrapWholeSymbolDataRef()`, and `common::maxRank` from Fortran support.

## Integration points
The class is declared in `check-select-rank.h` and participates in semantic traversal after expression analysis has annotated selectors and constant rank expressions. It emits diagnostics through `SemanticsContext` and uses parser source-location utilities for accurate error sites.

## Risks
The implementation indexes a fixed array by rank value after range validation; keeping that validation before indexing is essential. If selector extraction fails because expression analysis did not annotate a parse node, diagnostics can be less specific. The `RANK (*)` pointer/allocatable restriction is only checked when the selector was successfully saved as a symbol.

## Test/build signals
Tests should include valid assumed-rank selectors, non-assumed-rank selectors, selectors that are expressions rather than whole variables, duplicate `DEFAULT`, duplicate `*`, duplicate numeric rank values, out-of-range numeric ranks, and `RANK (*)` with pointer or allocatable assumed-rank entities. Build coverage should ensure the parser tuple access remains valid as parse-tree definitions evolve.
