# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/dbg-arg.c

## Purpose
Checks debug info for a pointer argument across register moves in a loop.

## Important APIs/Data Structures
Defines nested `struct _mtx`, `foobar(struct _mtx *mutex)`, helper `bar`, and Dexter watch for `*mutex`.

## Control Flow
`main` initializes `_mtx` and calls `foobar`; Dexter stops after local setup before the loop and inspects the pointer argument.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Debugger availability, optimizer behavior, and platform-specific debug formats can make the observed variable locations fragile.

## Test/Build Signals
RUN disables fast-isel and builds with `-g`; Dexter expects `*mutex` retrievable at `l_assign`.
