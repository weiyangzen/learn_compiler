# Research: sources/llvm-project/flang/lib/Semantics/check-return.cpp

## Purpose
This file implements semantic checks for Fortran `RETURN` statements. It enforces the rule that `RETURN` appears only within an eligible main program, function, or subroutine context, and that a return expression is only accepted in subroutine subprograms.

## Important APIs/data structures
`ReturnStmtChecker::Leave(const parser::ReturnStmt &)` is the sole checker entry point. It reads the current source location from `SemanticsContext`, maps it to a `Scope`, finds the containing program unit, and emits diagnostics. The local helper `FindContainingSubprogram(const Scope &)` normalizes a starting scope to the enclosing program unit and returns only main-program or subprogram scopes.

Important data types are `parser::ReturnStmt`, `SemanticsContext`, `Scope`, and `Symbol`. `returnStmt.v` is used as the presence test for the optional scalar integer expression on `RETURN`.

## Control flow
On leaving a `ReturnStmt`, the checker asks the context for the scope at the current location. It then finds the containing main program or subprogram. If no such scope is found, this checker does not emit a diagnostic here, relying on other semantic/parser checks for invalid placement. If a return expression exists and the containing scope is a main program or function, it emits an error. If no expression exists but the scope is a main program, it emits a portability warning for `RETURN` in a main program.

## Dependencies
The implementation depends on parse-tree definitions for `ReturnStmt`, parser diagnostic text support, semantic scope/tool helpers such as `GetProgramUnitContaining()` and `IsFunction()`, and language feature handling for `ProgramReturn` warnings.

## Integration points
The class is declared in `check-return.h` and is intended to be registered with the broader semantic traversal machinery through `BaseChecker`. It integrates with `SemanticsContext::Say()` and `SemanticsContext::Warn()` for diagnostics and with scope ownership metadata to determine whether a return appears in a main program, function, or subroutine.

## Risks
The checker assumes `context_.location().value()` is available during `Leave`; an unexpected missing location would fail before diagnostics. The helper only recognizes main-program and subprogram scopes, so behavior for invalid or unusual parse contexts is intentionally minimal. The expression-specific rule depends on `IsFunction(*subprogramScope->GetSymbol())`; a malformed subprogram scope without a symbol would be risky, though semantic scopes are expected to be well formed.

## Test/build signals
Good tests should cover `RETURN expr` in subroutines, functions, and main programs; plain `RETURN` in main programs with portability warnings enabled; and nested scopes where `GetProgramUnitContaining()` must find the enclosing subprogram. Build signals are ordinary compilation of the semantics library and successful linkage against parser, semantics tools, and support feature diagnostics.
