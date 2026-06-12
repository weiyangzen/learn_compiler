# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/memvars/loop.c

## Purpose
Documents lost parameter location coverage after argument promotion in a loop.

## Important APIs/Data Structures
Uses noinline static `use(const int*)`, `do_thing`, `fun(int param)`, and Dexter watches for `*p` and `param`.

## Control Flow
`fun` loops while passing `&param` to a read-only helper; comments show the expected register location and current loss.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Known expected failure for loop-header coverage.

## Test/Build Signals
RUN builds `-O3 -glldb`; `XFAIL:*`.
