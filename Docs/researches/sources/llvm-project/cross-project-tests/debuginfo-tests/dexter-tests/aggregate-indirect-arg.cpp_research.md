# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/aggregate-indirect-arg.cpp

## Purpose
Checks that an aggregate argument passed indirectly into a C++ method remains inspectable in the debugger.

## Important APIs/Data Structures
Defines `SVal`, `A::foo(SVal)`, `bar(SVal&)`, and Dexter watches for `v.Data` and `v.Kind`.

## Control Flow
`main` initializes `SVal`, calls `A::foo`, and Dexter stops at the method body to inspect the copied aggregate.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds `-O0 -g` and Dexter expects `v.Data == 0` and `v.Kind == 2142` at label `foo`.
