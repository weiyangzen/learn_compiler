# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/optnone-struct-and-methods.cpp

## Purpose
Tests `optnone` debug visibility for C++ structs, methods, nested enums, unions, and inline helper calls.

## Important APIs/Data Structures
Defines anonymous-namespace struct `A`, nested data types, global `a_global_ptr`, constructor/destructor/getData, and many field watches.

## Control Flow
`main` constructs `A`, calls `getData`, and leaves scope; Dexter checks object fields in constructor, method, and destructor stops.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds at `-O2` and `-O0` with `-g`; Dexter validates LLDB state.
