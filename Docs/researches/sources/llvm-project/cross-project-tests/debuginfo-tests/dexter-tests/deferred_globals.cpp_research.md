# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/deferred_globals.cpp

## Purpose
Ensures a local variable's debug info does not hide a global with the same name in another function.

## Important APIs/Data Structures
Defines global `const int d = 100`, local `const int d = 4` in `main`, and `foo` returning the global.

## Control Flow
Dexter watches `d` in `main` and in `foo` to confirm scope resolution changes correctly.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds `-O0 -g`; Dexter expects `d` as 4 at `main` and 100 at `foo`.
