# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/memvars/implicit-ptr.c

## Purpose
Documents desired `DW_OP_implicit_pointer` behavior for promoted pointer arguments and inlined pointer-to-local values.

## Important APIs/Data Structures
Uses globals, `use_promote(const int*)`, `use_inline(const int*)`, `fun(int param)`, and Dexter watches `param`, `*pa`, and `*pb`.

## Control Flow
`fun` passes `&param` to a noinline read-only function and an always-inline function; Dexter wants dereferenceable promoted pointers.

## Dependencies
Depends on clang/clang-cl as specified by RUN lines, Dexter, the requested debugger feature such as LLDB or dbgeng, and platform gates in comments.

## Integration Points
Integrates compiler-generated debug info with an end-to-end debugger session driven by Dexter expectations.

## Risks
Expected failure records missing implicit-pointer support.

## Test/Build Signals
RUN builds `-O3 -glldb`; `XFAIL:*` because LLVM lacks the needed support.
