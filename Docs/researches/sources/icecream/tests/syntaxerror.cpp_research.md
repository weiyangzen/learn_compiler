# Research: sources/icecream/tests/syntaxerror.cpp

## Purpose
This file is an intentional parse-failure fixture used to test error propagation and diagnostic reporting.

## Important APIs/Data Structures
- Function `f()` contains nonsensical tokens: `catch throw break auto;` and `nonsense;`.

## Control Flow
- The file should fail during parsing or semantic analysis before any runtime artifact is produced.

## Dependencies
- A C++ compiler.

## Integration Points
- Useful for confirming that remote compile failures preserve compiler diagnostics and nonzero status codes.

## Risks
- None; the invalid syntax is deliberate.

## Test/Build Signals
- Expected signal is a compilation failure with syntax diagnostics.
