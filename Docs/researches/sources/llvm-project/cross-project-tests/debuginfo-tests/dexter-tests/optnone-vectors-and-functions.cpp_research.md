# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/optnone-vectors-and-functions.cpp

## Purpose
Checks `optnone` template vector functions and ext-vector debug visibility under optimized builds.

## Important APIs/Data Structures
Defines `int4`, `TypeTraits<int4>`, template functions `test1`-`test4`, and element-wise Dexter watches.

## Control Flow
`main` creates vectors, chains template calls, and Dexter checks vector elements, temporaries, and loop indices.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds at `-O2` and `-O0`; some debugger-specific expectations are commented as FIXME.
