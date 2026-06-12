# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/memvars/merged-store.c

## Purpose
Tracks incorrect parameter debug value after stores are merged through PHI/select simplification.

## Important APIs/Data Structures
Uses `esc`, `fluff`, `fun(int parama, int paramb)`, and Dexter watch for `parama`.

## Control Flow
`fun` conditionally assigns `parama = paramb`, stops at `fluff`, then escapes `parama`; expected value is 20.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Expected failure documents missing debug updates for merged values.

## Test/Build Signals
RUN builds `-O3 -glldb`; `XFAIL:*` for PR48719.
