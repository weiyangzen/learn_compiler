# Research: sources/gcc/libssp/vsprintf-chk.c

## Purpose
Provides `__vsprintf_chk`, the `va_list`-accepting checked backend for fortified `vsprintf`.

## Important APIs/data structures
- `int __vsprintf_chk(char *s, int flags, size_t slen, const char *format, va_list arg)`.
- Uses `INT_MAX` to decide whether a bounded `vsnprintf` path is representable.
- Requires `HAVE_USABLE_VSNPRINTF`.

## Control flow
If `slen` exceeds `INT_MAX`, the function cannot safely pass the bound to `vsnprintf`, so it falls back to raw `vsprintf`. Otherwise it formats with `vsnprintf(s, slen, format, arg)` and treats any nonnegative return value greater than or equal to `slen` as an overflow condition that triggers `__chk_fail()`. Successful calls return libc's formatting result.

## Dependencies
Depends on `config.h`, `<ssp/ssp.h>`, `<stdarg.h>`, `<limits.h>`, `<stdio.h>`, the `HAVE_USABLE_VSNPRINTF` configure result, and `__chk_fail()` from `ssp.c`.

## Integration points
`ssp/stdio.h` rewrites fortified `vsprintf` to `__builtin___vsprintf_chk`, which can resolve to this implementation. It is the `va_list` sibling of `sprintf-chk.c` and shares the same configure-time gating.

## Risks
The compatibility fallback to `vsprintf` for huge bounds drops explicit overflow detection in that path. Any libc with surprising `vsnprintf` return conventions would also undermine the truncation check.

## Test/build signals
Build presence depends on `HAVE_USABLE_VSNPRINTF`. Runtime tests should exercise both the bounded `vsnprintf` path and the large-bound fallback, plus the abort behavior when formatted output would equal or exceed `slen`.
