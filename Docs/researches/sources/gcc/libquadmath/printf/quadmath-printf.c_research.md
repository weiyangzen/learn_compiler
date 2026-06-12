# Research: sources/gcc/libquadmath/printf/quadmath-printf.c

## Purpose
Provides the public `quadmath_snprintf` entry point and, when available, glibc printf-hook registration for `%Q` formatting of `__float128`.

## Important APIs/data structures
- `int quadmath_snprintf(char *str, size_t size, const char *format, ...)`: stripped-down local formatter supporting one `%Q[efgaEFGA]` conversion.
- `size_t __quadmath_do_pad(...)`: shared padding helper for both file-backed and string-backed sinks.
- `struct __quadmath_printf_file`: sink abstraction for output destination.
- Hook helpers under `HAVE_PRINTF_HOOKS`:
  - `flt128_va`
  - `flt128_ais`
  - `flt128_printf_fp`
  - `flt128_printf_fphex`
  - constructor/destructor registration functions

## Control flow
- `quadmath_snprintf` parses a single format specification:
  - flags,
  - width,
  - precision,
  - mandatory `Q` modifier,
  - one floating specifier.
- Builds a local `printf_info`, wraps the output buffer in `__quadmath_printf_file`, extracts the `__float128` vararg, and dispatches to either `__quadmath_printf_fp` or `__quadmath_printf_fphex`.
- The glibc-hook block registers a custom argument type, modifier `Q`, and specifier callbacks for `fFeEgGaA` at library load, then unregisters specifiers on unload.
- `flt128_ais` also contains compatibility logic for older glibc hook argument typing behavior.

## Dependencies
- `quadmath-printf.h` for sink definitions and formatter declarations.
- Standard varargs and stdio/string support.
- Optional glibc printf hook API from `<printf.h>`.

## Integration points
- Central dispatcher for [`printf_fp.c`](../../../../../../sources/gcc/libquadmath/printf/printf_fp.c) and [`printf_fphex.c`](../../../../../../sources/gcc/libquadmath/printf/printf_fphex.c).
- Publicly exposed through `quadmath.h` as `quadmath_snprintf`.
- Constructor registration lets plain glibc `printf` understand `%Q` formats when libquadmath is loaded in an environment with hook support.

## Risks
- `quadmath_snprintf` intentionally supports only a narrow format subset; callers expecting full `snprintf` semantics may misinterpret failures (`-1`).
- Hook registration is process-global and limited by glibc’s inability to unregister custom types/modifiers cleanly.
- Compatibility path in `flt128_ais` depends on glibc version macros and could drift as libc behavior changes.

## Test/build signals
- Build-time feature `HAVE_PRINTF_HOOKS` decides whether constructor-based integration exists.
- Basic verification is successful formatting of narrow-buffer outputs, truncation behavior, and glibc `%Q` interop when hooks are enabled.
