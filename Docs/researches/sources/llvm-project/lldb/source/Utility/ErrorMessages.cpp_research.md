# Research: sources/llvm-project/lldb/source/Utility/ErrorMessages.cpp

## Purpose
`ErrorMessages.cpp` centralizes string conversion for LLDB expression-result enum values. It gives callers readable descriptions for expression evaluation outcomes.

## Important APIs/data structures
The important API is `lldb_private::toString(lldb::ExpressionResults)`. It switches over `lldb::ExpressionResults` enum cases and returns a `std::string`.

## Control flow
The function maps known expression-result enumerators to fixed text. For unhandled enum values, it uses LLVM error handling to flag unreachable/default behavior rather than silently inventing a message.

## Dependencies
The file depends on `ErrorMessages.h` and LLVM `ErrorHandling`.

## Integration points
Expression evaluators, command output, diagnostics, and tests can use this helper to display consistent result text instead of duplicating enum-to-string switches.

## Risks
Whenever `lldb::ExpressionResults` gains new enumerators, this switch must be updated or callers can hit an unreachable path. The returned strings become user-visible and test-visible contract.

## Test/build signals
`ErrorMessages.cpp` is part of `lldbUtility`. Compile warnings for incomplete switches and unit tests for every enum value are the best signals.
