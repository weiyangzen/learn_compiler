# Research: sources/gcc/libquadmath/printf/quadmath-printf.h

## Purpose
Defines the shared formatting interface and portability shims for libquadmath printf support.

## Important APIs/data structures
- `struct printf_info`: imported from glibc when available, otherwise redefined locally with flag/width/precision fields.
- `struct __quadmath_printf_file`: abstracts either `FILE *` output or string-buffer output.
- Formatter declarations:
  - `__quadmath_printf_fp`
  - `__quadmath_printf_fphex`
  - `__quadmath_do_pad`
- Inline sink helpers:
  - `__quadmath_do_put`
  - `__quadmath_do_putc`
- Macros `PUT`, `PAD`, `PUTC`, `L_`, `nl_langinfo_wc`.

## Control flow
- No standalone runtime flow; this header centralizes portability choices:
  - wide-character fallback to plain char APIs,
  - local `printf_info` substitute when libc lacks printf hooks,
  - ctype fallback macros when `<ctype.h>` is unavailable.
- Inline write helpers branch on `file_p` to either call stdio functions or append into a bounded output buffer while still tracking total logical length.

## Dependencies
- Standard C headers for stdio, locale, ctype, wchar, limits.
- `quadmath-imp.h` and `gmp-impl.h`.
- Optional `<printf.h>` for hook-mode integration.

## Integration points
- Included by every quadmath printf implementation file.
- Bridges internal quadmath formatting code to glibc’s `printf_info` contract when possible.
- Supplies the sink abstraction consumed by `quadmath_snprintf` and the file-based hook callbacks.

## Risks
- Portability shims duplicate libc structures and character APIs; divergence from real libc contracts would be hard to diagnose.
- Narrow-buffer writes intentionally advance `len` by requested size, not copied size, to mimic `snprintf`; misuse of this behavior could lead to confusion.

## Test/build signals
- Feature macros such as `HAVE_PRINTF_HOOKS`, `HAVE_WCHAR_H`, `HAVE_LOCALE_H`, and `HAVE_CTYPE_H` materially change the compiled interface.
- Successful builds across platforms without glibc hooks or wide-char support are the main signal this portability layer still matches expectations.
