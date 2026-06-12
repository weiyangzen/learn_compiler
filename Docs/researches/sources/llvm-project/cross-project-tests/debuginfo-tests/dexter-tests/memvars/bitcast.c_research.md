# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/memvars/bitcast.c

## Purpose
Documents suboptimal variable location coverage when debug declares are lowered through bitcasts around stack homes.

## Important APIs/Data Structures
Uses globals `g`/`five`, noinline `getint`, `alias(char*)`, locals `x`, `y`, `z`, and Dexter range watches.

## Control Flow
`main` initializes locals through calls, passes their addresses through char-pointer casts, and Dexter checks values across labeled lines.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Known suboptimal coverage is the point of the test; it is expected to fail.

## Test/Build Signals
RUN builds `-O3 -glldb`; file is `XFAIL:*` while documenting expected watches.
