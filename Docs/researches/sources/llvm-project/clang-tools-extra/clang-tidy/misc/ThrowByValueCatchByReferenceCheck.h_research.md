# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/ThrowByValueCatchByReferenceCheck.h

## Purpose
Declares the C++ check for throw-by-value and catch-by-reference exception handling.

## Important APIs/Data Structures
`ThrowByValueCatchByReferenceCheck` derives from `ClangTidyCheck`, gates to C++, overrides option storage, matcher registration, and `check`, and declares helper methods for throw/catch analysis. It stores option booleans and max-size values.

## Control Flow
The implementation matches throw and catch AST nodes, then uses the private helpers to emit diagnostics.

## Dependencies
Includes clang-tidy base APIs.

## Integration Points
Registered as `misc-throw-by-value-catch-by-reference`.

## Risks
`MaxSize` is mutable because target-dependent defaulting is completed after construction.

## Test/Build Signals
Tests should verify option round-trip and C++ language gating.
