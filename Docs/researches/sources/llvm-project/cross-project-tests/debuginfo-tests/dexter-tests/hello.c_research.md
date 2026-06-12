# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/hello.c

## Purpose
Minimal Windows dbgeng smoke test for local variable inspection.

## Important APIs/Data Structures
Uses `printf`, local `int x = 42`, and `__debugbreak()` as the stop point.

## Control Flow
The program prints, initializes `x`, breaks, and Dexter watches `x`.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN builds with `clang_cl /Z7 /Zi`; Dexter expects `x == 42` at `stop`.
