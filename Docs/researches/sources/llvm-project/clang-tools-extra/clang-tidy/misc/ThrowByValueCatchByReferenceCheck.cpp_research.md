# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/ThrowByValueCatchByReferenceCheck.cpp

## Purpose
Implements a C++ exception-safety check requiring exceptions to be thrown by value and caught by reference, with optional warnings for non-temporary throws and large trivial catch-by-value objects.

## Important APIs/Data Structures
Options are `CheckThrowTemporaries`, `WarnOnLargeObject`, and `MaxSize`. Helpers classify `DeclRefExpr` references to function parameters and catch variables. `MaxSize` is lazily defaulted to the target `size_t` width when the AST context is available.

## Control Flow
`registerMatchers` binds throw expressions and catch statements. `check` dispatches to throw and catch diagnostic helpers. Throw diagnostics warn on pointer throws except string literals and rethrowing catch variables, and optionally require anonymous temporaries rather than arbitrary lvalues/calls. Catch diagnostics warn on pointer catches except character pointers, non-trivial catch-by-value, and optionally large trivial catch-by-value.

## Dependencies
Uses clang AST matchers, exception AST nodes, type queries, AST context type-size APIs, and clang-tidy options.

## Integration Points
Registered as `misc-throw-by-value-catch-by-reference`; C++ only.

## Risks
Anonymous-temporary detection follows limited expression shapes. Pointer-to-character catches are intentionally exempt to align with string literal throwing. Size thresholds are target-dependent.

## Test/Build Signals
Tests should cover pointer throws, string literal throws, catch-variable rethrows, lvalue throws, copy/move construction, trivial/non-trivial catches, large object thresholds, and option storage.
