# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/memvars/unused-merged-value.c

## Purpose
Ensures an unused merged parameter value is treated as optimized out rather than carrying incorrect stale location info.

## Important APIs/Data Structures
Uses `fluff`, `fun(int parama, int paramb)`, and a low-threshold Dexter watch for `parama`.

## Control Flow
`fun` conditionally assigns `parama`, stops at `fluff`, and returns `paramb`; comments explain why no PHI/dbg.value is produced.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
This is a nuanced regression guard where absence of a location can be preferable to an incorrect one.

## Test/Build Signals
RUN builds `-O3 -glldb` with `--fail-lt 0.1` to accept optimized-out as a better outcome.
