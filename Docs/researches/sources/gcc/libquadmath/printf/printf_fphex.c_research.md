# Research: sources/gcc/libquadmath/printf/printf_fphex.c

## Purpose
Formats `__float128` values in C99 hexadecimal floating notation for `%Qa` and `%QA`.

## Important APIs/data structures
- `int __quadmath_printf_fphex(struct __quadmath_printf_file *fp, const struct printf_info *info, const void *const *args)`: sole exported formatter in this file.
- `ieee854_float128`: union view used to extract sign, exponent, and mantissa fields.
- `_itoa`, `_itoa_word`, `_itowa`, `_itowa_word`: integer-to-string helpers used to render mantissa and exponent digits.
- `get_rounding_mode()` and `round_away()`: reused for hex-digit rounding.

## Control flow
- Determines locale decimal point for narrow and wide output.
- Loads the `__float128` argument and handles `NaN`/`Inf` as early special cases with sign and width padding.
- Reconstructs the raw hexadecimal mantissa from the four stored mantissa words, chooses leading digit `0` or `1`, and derives the printed binary exponent including denormal handling.
- Trims trailing zero hex digits, applies requested precision, and optionally rounds away from zero / to nearest depending on the active floating-point mode.
- Emits sign, `0x`/`0X` prefix, leading digit, optional radix point, mantissa digits, `p`/`P` exponent marker, exponent sign, and exponent decimal digits with width padding on either side.

## Dependencies
- `quadmath-rounding-mode.h`, `quadmath-printf.h`, `_itoa.h`, `_itowa.h`.
- C library locale and classification helpers such as `nl_langinfo`, `localeconv`, `isupper`, `tolower`.
- `isnanq`, `isinfq`, `signbitq` and the quadmath internal union layout.

## Integration points
- Called from [`sources/gcc/libquadmath/printf/quadmath-printf.c`](../../../../../../sources/gcc/libquadmath/printf/quadmath-printf.c) when the format specifier is `a` or `A`.
- Shares sink/padding macros with the decimal formatter through `quadmath-printf.h`.
- Depends on the same `printf_info` contract as glibc printf hooks.

## Risks
- The rounding code works on hex digits rather than binary bits directly; subtle off-by-one errors here would show up only around boundary precisions.
- Assumes ASCII ordering for digit/letter increment logic during round-up.
- Denormal exponent reconstruction is hand-coded and easy to break if the union layout or bias constants change.

## Test/build signals
- Build requires the integer formatting helpers and quadmath internal layout headers to match.
- Runtime validation should include `%Qa/%QA` for zeros, subnormals, infinities, NaNs, and precision boundaries under non-default rounding modes.
