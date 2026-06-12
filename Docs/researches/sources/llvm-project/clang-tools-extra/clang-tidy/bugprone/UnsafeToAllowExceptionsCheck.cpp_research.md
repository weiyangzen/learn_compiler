# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnsafeToAllowExceptionsCheck.cpp

## Purpose
Implements warnings for functions where allowing exceptions is unsafe but an explicit potentially-throwing exception specification is present.

## Important APIs/data structures
Defines matcher `isExplicitThrow`, option `CheckedSwapFunctions`, and diagnostics for destructors, move operations, selected swap-like functions, and `main`.

## Control flow
`registerMatchers()` binds definitions with explicit throw specs that are destructors, move constructors, move assignment operators, nonzero-parameter configured swap functions, or `main`. `check()` emits the function-specific diagnostic.

## Dependencies
Uses AST matchers, exception specification APIs, option-list parsing, and C++ exception language support from the header.

## Integration points
Implements `UnsafeToAllowExceptionsCheck.h`; registration is outside the listed files.

## Risks
Function-name matching for swap-like functions is configurable but syntactic, and only explicit throw specifications with valid source ranges are reported.

## Test/build signals
Tests should cover explicit `throw(...)`, `noexcept(false)` forms if represented as explicit throw, destructors, moves, swap names, zero-parameter functions, `main`, and option storage.
