# Research: sources/gcc/libssp/gets-chk.c

## Purpose
Implements `__gets_chk`, the fortified runtime replacement for `gets`. Its job is to preserve the old API surface while detecting inputs that exactly fill or exceed the compiler-known destination buffer.

## Important APIs/data structures
- `char *__gets_chk(char *s, size_t slen)` is the exported checked entry point.
- `slen` is the destination bound supplied by GCC fortify machinery.
- It uses `gets`, `fgets`, `stdin`, `alloca`, `malloc`, `free`, `strlen`, and `memcpy`, and calls `__chk_fail()` on overflow.

## Control flow
If the bound is at least `INT_MAX`, the function gives up on internal checking and falls back to plain `gets`. Otherwise it allocates a temporary buffer of `slen + 1` bytes on the stack for small requests and on the heap for larger ones. It reads with `fgets`, strips a trailing newline from the temporary data, treats a full-length line (`len == slen`) as overflow, copies the validated bytes into the caller buffer, null-terminates, frees heap storage when used, and returns either `s` or the libc read result.

## Dependencies
Depends on `config.h` feature macros, `<ssp/ssp.h>` for fortified declarations, libc stdio/string/allocation routines, and the fail path implemented in `ssp.c`.

## Integration points
The inline `gets` wrapper in `ssp/stdio.h` routes bounded calls here when `__ssp_bos(__str)` is known. This file is one of the few places where libssp emulates a dangerous libc API instead of just prechecking arguments and delegating directly.

## Risks
The fallback to raw `gets` when the bound is huge or allocation fails preserves compatibility but weakens safety exactly when the checked path cannot proceed. The logic also intentionally aborts when input length equals buffer size, because `gets` semantics would require an unseen terminator beyond the object bound.

## Test/build signals
Build success depends on `gets` being declared or synthesized through `HAVE_DECL_GETS`. Runtime confidence comes from cases where short lines are copied successfully, newline stripping behaves as expected, and exact-fit or longer lines terminate through `__chk_fail()` rather than overrunning `s`.
