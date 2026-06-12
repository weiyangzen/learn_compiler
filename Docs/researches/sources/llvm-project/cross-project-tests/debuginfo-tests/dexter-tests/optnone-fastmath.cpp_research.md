# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/optnone-fastmath.cpp

## Purpose
Compares `optnone` debugging behavior at `-O2 -ffast-math` with unoptimized behavior for floating-point expressions.

## Important APIs/Data Structures
Defines several `optnone` float test functions covering division, distributivity, associativity, and simplification patterns.

## Control Flow
`main` calls each test; Dexter watches arguments, temporaries, and results at labeled lines.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds at `-O2` and `-O0` with `-ffast-math -g`; Dexter expects O0-like stepping/values.
