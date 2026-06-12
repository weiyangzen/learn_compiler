# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/memvars/struct-dse.c

## Purpose
Documents debug-info expectations for an escaped struct variable with dead and killing stores.

## Important APIs/Data Structures
Defines `struct Nums`, global `glob`, `esc(struct Nums*)`, and watches `nums.c`.

## Control Flow
`main` initializes `nums.c`, prints, overwrites it, prints again, escapes the struct, and Dexter checks field values.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Expected failure records a LowerDbgDeclare limitation for structs.

## Test/Build Signals
RUN builds `-O2 -glldb`; `XFAIL:*` because struct dbg.declares are not fully lowered.
