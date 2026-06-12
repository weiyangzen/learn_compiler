# Research: sources/llvm-project/flang/lib/Semantics/check-data.h

## Purpose

Declares `DataChecker`, the semantic checker for Fortran `DATA` statements and declaration initializations written with data-statement values. It validates data objects, tracks implied-do index handling, accumulates data initializations, and later converts them into per-symbol static initializers.

## Important APIs/data structures

- `DataChecker` derives virtually from `BaseChecker`.
- Visitor hooks include `Leave(DataStmtObject)`, `Leave(DataIDoObject)`, `Enter/Leave(DataImpliedDo)`, `Leave(DataStmtSet)`, and `Leave(EntityDecl)`.
- `CompileDataInitializationsIntoInitializers()` performs the final conversion from accumulated data initialization records to symbol initializers.
- Private state includes `DataInitializations inits_`, `evaluate::ExpressionAnalyzer exprAnalyzer_`, and `currentSetHasFatalErrors_`.
- Private helper declarations cover repetition counts, subscript checks, and legacy initialization handling.

## Control flow

During semantic walking, `DataChecker` analyzes each data object and implied-do object as it leaves the parse subtree. Each complete data-statement set is accumulated only if no fatal object errors were seen. After all DATA processing, a separate finalization call compiles accumulated initializations into static initializer data.

## Dependencies

The header depends on `data-to-inits.h`, interval support, evaluate designator folding and initial-image support, semantic expression analysis, semantic checker infrastructure, and STL containers. Parser data-statement node types are forward-declared.

## Integration points

`DataChecker` bridges parse-tree DATA syntax to `DataInitializations`, then to symbol initializers through `data-to-inits`. It owns an `ExpressionAnalyzer`, so it can analyze DATA-specific designators and implied-do indices outside the normal expression path.

## Risks

The final conversion must be called after all DATA statements have been visited; otherwise accumulated initializations remain unapplied. `currentSetHasFatalErrors_` is per data-stmt-set state, so incorrect reset timing would either suppress valid initializations or accumulate invalid ones.

## Test/build signals

Build signals include successful compilation against `data-to-inits` and evaluate expression analysis. Tests should cover DATA implied-do indices, invalid DATA objects, declaration initialization with data-statement values, fatal-error suppression, and final static initializer generation.
