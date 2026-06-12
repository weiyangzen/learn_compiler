# Research: sources/gcc/libssp/snprintf-chk.c

## Purpose
Implements `__snprintf_chk`, the checked variadic entry point for fortified `snprintf`.

## Important APIs/data structures
- `int __snprintf_chk(char *s, size_t n, int flags, size_t slen, const char *format, ...)`.
- Uses a `va_list` to forward into `vsnprintf`.
- The implementation is gated by `HAVE_USABLE_VSNPRINTF`.

## Control flow
If the caller-specified write bound `n` exceeds the compiler-known object size `slen`, the function aborts immediately. Otherwise it starts a `va_list`, calls `vsnprintf(s, n, format, arg)`, ends the list, and returns libc's result. The `flags` parameter is accepted for ABI compatibility but unused.

## Dependencies
Depends on `config.h` for `HAVE_USABLE_VSNPRINTF`, `<ssp/ssp.h>`, `<stdarg.h>`, `<stdio.h>`, and `__chk_fail()` from `ssp.c`.

## Integration points
`ssp/stdio.h` rewrites `snprintf` to `__builtin___snprintf_chk`, which feeds this runtime symbol when fortify is active. Whether the symbol exists is determined by the behavioral `vsnprintf` probe in `configure.ac`.

## Risks
The wrapper trusts libc `vsnprintf` semantics once the size precheck passes. On targets where the configure-time runtime test cannot execute or deems `vsnprintf` unusable, the symbol disappears entirely, changing fortify coverage for formatted output.

## Test/build signals
Compilation of this file is a direct signal that `configure` judged `vsnprintf` usable. Runtime tests should confirm that `n <= slen` behaves like `vsnprintf` and `n > slen` aborts before any formatting work occurs.
