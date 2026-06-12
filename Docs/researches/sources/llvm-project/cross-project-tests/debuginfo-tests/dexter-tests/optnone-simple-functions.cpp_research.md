# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/optnone-simple-functions.cpp

## Purpose
Checks `optnone` simple arithmetic and control-flow functions debug like O0 even in optimized builds.

## Important APIs/Data Structures
Defines `test1` through `test5`, global `num_iterations`, and `main_result` watches.

## Control Flow
`main` calls each function; Dexter checks step order and variable values through labels.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds at `-O2` and `-O0`; requires LLDB and feature `D136396`.
