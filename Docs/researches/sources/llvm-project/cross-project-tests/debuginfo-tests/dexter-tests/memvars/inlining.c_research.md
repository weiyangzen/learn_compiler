# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/memvars/inlining.c

## Purpose
Positive test that a once-escaped parameter remains readable after inlining and mem2reg.

## Important APIs/Data Structures
Uses always-inline `use(int*)`, noinline `fun(int param)`, and Dexter range watch for `param`.

## Control Flow
`fun` steps around `use(&param)` with volatile markers; Dexter expects `param == 5` throughout.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Future optimization changes can alter exact stepping locations.

## Test/Build Signals
RUN builds `-O2 -glldb` and expects `param` from `s1` to `s2`.
