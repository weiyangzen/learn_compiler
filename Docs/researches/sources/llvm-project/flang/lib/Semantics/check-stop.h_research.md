# Research: sources/llvm-project/flang/lib/Semantics/check-stop.h

## Purpose
This header declares the semantic checker for `STOP` and `ERROR STOP` statements. It provides the visitor hook used to validate stop-code type and kind.

## Important APIs/data structures
`StopChecker` virtually derives from `BaseChecker`, stores `SemanticsContext &`, and exposes `void Enter(const parser::StopStmt &)`. The parser stop-statement type is forward declared.

## Control flow
There is no runtime control flow in the header. Construction binds the checker to semantic context; traversal calls `Enter` when a `StopStmt` is reached.

## Dependencies
The header includes `flang/Semantics/semantics.h` for `BaseChecker` and `SemanticsContext`. It depends on the parser namespace only through a forward declaration.

## Integration points
The class integrates with the shared semantic checker set and delegates all behavior to `check-stop.cpp`. Its comment documents that both `STOP` and `ERROR STOP` statements are in scope.

## Risks
The visitor signature must match the parse tree and traversal framework. The context reference lifetime is external and must exceed the checker lifetime.

## Test/build signals
Compilation validates the declaration and forward-declared parser type use. Behavioral tests should use ordinary semantic analysis over Fortran source containing stop statements.
