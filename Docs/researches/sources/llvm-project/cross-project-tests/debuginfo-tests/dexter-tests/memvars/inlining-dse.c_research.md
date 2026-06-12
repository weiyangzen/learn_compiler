# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/memvars/inlining-dse.c

## Purpose
Documents expected tracking of an escaped parameter through inlining, mem2reg, and dead-store elimination.

## Important APIs/Data Structures
Uses always-inline `use(int*)`, `fun(int param)`, globals, and Dexter program-state expectations for inlined and caller frames.

## Control Flow
`fun` calls `use(&param)`, which writes 255; Dexter checks param before, during, and after the inlined call.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Known failing behavior around DSE/inlining debug locations.

## Test/Build Signals
RUN builds `-O2 -glldb`; `XFAIL:*` for PR47946.
