# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/stack-var.c

## Purpose
Checks a simple stack variable remains visible before and after passing its address to an optnone noinline function.

## Important APIs/Data Structures
Defines noinline/optnone `bar(int*)`, local `test`, and Dexter watches.

## Control Flow
`main` assigns `test = 23`, calls `bar(&test)`, and returns `test`; Dexter checks both labeled lines.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds with `-O -glldb`; Dexter expects `test == 23` before and after the call.
