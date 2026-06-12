# Research: sources/llvm-project/flang/lib/Semantics/check-stop.cpp

## Purpose
This file implements semantic checks for `STOP` and `ERROR STOP` stop codes. It verifies that a stop code, when present, is an integer or character expression of default kind.

## Important APIs/data structures
`StopChecker::Enter(const parser::StopStmt &)` is the only visitor entry point. It extracts `std::optional<parser::StopCode>` from the parse-node tuple, retrieves the analyzed expression through `GetExpr(context_, stopCode)`, and uses type helper functions to validate category and kind.

Important data types include `parser::StopStmt`, `parser::StopCode`, `SomeExpr`, `SemanticsContext`, and `common::TypeCategory`.

## Control flow
When entering a stop statement, the checker extracts the optional stop code. If no analyzed expression exists, it emits no diagnostic here. If the expression is integer, it checks that the kind is default. If it is character, it also checks for default kind. Any other type produces an error that the stop code must be integer or character.

## Dependencies
The checker depends on parser parse-tree tuple layout, evaluate expression type metadata, semantic tools `ExprHasTypeCategory()` and `ExprTypeKindIsDefault()`, parser source-location utilities, and Fortran type category definitions.

## Integration points
`StopChecker` is declared in `check-stop.h` and participates in the semantic visitor framework. It relies on earlier expression analysis for expression attachment and emits diagnostics through `SemanticsContext`.

## Risks
The checker only validates expressions that `GetExpr()` can retrieve; failed expression analysis may suppress these follow-on diagnostics. It treats default kind uniformly through `ExprTypeKindIsDefault()`, so target/default-kind configuration must be correct in `SemanticsContext`.

## Test/build signals
Tests should cover absent stop codes, default and non-default integer stop codes, default and non-default character stop codes, logical or real stop codes, and both `STOP` and `ERROR STOP` parse forms if they share `parser::StopStmt`. Build signals are successful compilation against evaluate expression APIs and parser tuple definitions.
