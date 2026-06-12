# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/optnone-loops.cpp

## Purpose
Verifies source-level debugging of `optnone` loops under optimized compilation.

## Important APIs/Data Structures
Defines `optnone` loop functions for memcpy-like loops, always-inline calls, counting, rotation, and vectorization-shaped loops.

## Control Flow
`main` initializes arrays and calls each loop function; Dexter limits steps and watches loop variables/array elements.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds `-O2 -g` and uses Dexter expectations across multiple loop labels.
