# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/namespace.cpp

## Purpose
Ensures namespace-qualified global variables are represented in debug info.

## Important APIs/Data Structures
Defines `namespace monkey { const int ape = 32; }` and watches `monkey::ape`.

## Control Flow
`main` prints the namespaced constant and Dexter stops at that line to evaluate the qualified name.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds `-g -O0`; Dexter expects `monkey::ape == 32`.
