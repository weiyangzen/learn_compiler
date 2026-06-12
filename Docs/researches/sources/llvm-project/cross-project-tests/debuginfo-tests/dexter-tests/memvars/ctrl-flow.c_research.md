# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/memvars/ctrl-flow.c

## Purpose
Positive test for variable locations when a local escapes on one control-flow path but not another.

## Important APIs/Data Structures
Defines `leak(int*)`, `fun(int cond)`, local `local`, and Dexter value expectations for two calls.

## Control Flow
`main` calls `fun(1)` and `fun(0)`; Dexter compares `local` at entry and return for both executions.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger observations depend on path-sensitive location coverage.

## Test/Build Signals
RUN builds `-O2 -glldb`; Dexter expects `local` values `0/0` and `2/1` at labels.
