# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/memvars/ptr-to.c

## Purpose
Checks that a pointer to a stack variable dereferences to the current variable value through optimization.

## Important APIs/Data Structures
Uses `esc(int*)`, local `local`, pointer `plocal`, and Dexter watches for `local`, `*plocal`, and equality.

## Control Flow
`main` takes `&local`, calls `esc`, then assigns a DSE candidate value; Dexter checks direct and indirect views.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Known failing pointer-location behavior is the subject of the test.

## Test/Build Signals
RUN builds `-O2 -glldb`; `XFAIL:*` due to incorrect dereference after escape.
