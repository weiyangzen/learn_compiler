# Research: sources/gcc/libiberty/concat.c

## Purpose
This file implements a small family of variable-argument string concatenation helpers used throughout GNU code to build heap-allocated or caller-buffered strings without manual length bookkeeping.

## Important APIs/data structures
- Public routines are `concat_length`, `concat_copy`, `concat_copy2`, `concat`, and `reconcat`.
- Internal helpers `vconcat_length` and `vconcat_copy` perform the real work over a `va_list`.
- Arguments are terminated by the first `NULL` pointer encountered.
- Global `libiberty_concat_ptr` is the destination used by `concat_copy2`.

## Control flow
`vconcat_length` iterates over each non-null string argument and accumulates `strlen` totals. `vconcat_copy` iterates over the same sequence, `memcpy`ing each string into the destination and writing a final NUL byte. `concat_length` and `concat_copy` are thin varargs wrappers around those helpers. `concat` first computes total length, allocates enough bytes with `XNEWVEC`, then copies all components into the new buffer. `reconcat` does the same but frees an existing `optr` after the new string is assembled. `concat_copy2` writes into the caller-managed global pointer.

## Dependencies
- Uses `config.h`, `ansidecl.h`, `libiberty.h`, and standard headers for varargs and strings.
- Depends on `XNEWVEC` for allocation and libc `strlen`, `memcpy`, and `free`.

## Integration points
- `Makefile.in` places `concat.o` in `REQUIRED_OFILES`, so all `libiberty` consumers get this utility set.
- The global `libiberty_concat_ptr` and the `alloca.c` globals suggest a pattern of exposing implementation hooks for macro-based convenience APIs elsewhere in `libiberty`.
- These helpers are likely widely reused by path construction, diagnostics, and temp-file code across GNU tools.

## Risks
- There is no overflow check on cumulative string length before allocation.
- `concat_copy2` depends on global mutable state and is not thread-safe.
- Passing a missing terminating `NULL` leads to undefined varargs traversal.
- `reconcat` assumes `optr` was allocated compatibly with `free`.

## Test/build signals
- `Makefile.in` treats `concat.o` as a required object and compiles standard, PIC, and `noasan` variants.
- The file includes a `#ifdef MAIN` test driver covering empty strings and multi-fragment concatenation.
- Public texinfo comments show the functions are part of the documented `libiberty` API surface rather than internal-only helpers.
