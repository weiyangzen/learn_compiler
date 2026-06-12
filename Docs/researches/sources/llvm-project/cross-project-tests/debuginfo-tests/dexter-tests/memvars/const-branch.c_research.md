# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/memvars/const-branch.c

## Purpose
Checks preservation of a parameter value after an escaped alloca becomes a constant along a branch.

## Important APIs/Data Structures
Uses `esc`, `thing`, `fun(int param)`, and a Dexter watch over `param`.

## Control Flow
`fun` escapes `param`, branches on it, and returns; comments explain lost coverage around lowered dbg.value and SelectionDAG combines.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
The source tracks a known target-specific debug-location limitation.

## Test/Build Signals
RUN builds `-O3 -glldb`; XFAIL on x86_64.
