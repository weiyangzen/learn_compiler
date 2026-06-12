# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/memvars/inline-escaping-function.c

## Purpose
Tracks incorrect debug location for a parameter after an escaping inline function is optimized and control flow is simplified.

## Important APIs/Data Structures
Uses always-inline `inlineme`, `fluff`, `fun(int param)`, and a Dexter watch for `param`.

## Control Flow
`fun` conditionally updates `param` via `inlineme(&param)`, then stops at `fluff`; expected value is 10.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
The test intentionally captures a known optimizer/debug-info gap.

## Test/Build Signals
RUN builds `-O3 -glldb`; `XFAIL:*` for PR48719.
