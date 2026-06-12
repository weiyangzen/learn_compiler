# Research: sources/gcc/libquadmath/strtod/strtod_l.c

## Purpose
Implements the core string-to-floating conversion algorithm that `strtoflt128` instantiates for `__float128`, including locale-aware parsing, exponent handling, multiprecision conversion, and rounding.

## Important APIs/data structures
- `FLOAT ____STRTOF_INTERNAL(const STRING_TYPE *nptr, STRING_TYPE **endptr, int group)`: main parser template entry point.
- Helper functions:
  - `overflow_value`
  - `underflow_value`
  - `round_and_return`
  - `str_to_mpn`
- Local MP storage via `MPN_VAR`, `retval[RETURN_LIMB_SIZE]`, `num`, and `den`.
- Template/config macros:
  - `FLOAT`, `FLT`, `MANT_DIG`, `MAX_EXP`, `MIN_EXP`, etc.
  - `MPN2FLOAT` callback to construct the final target float.
- Grouping validators from `grouping.h`.

## Control flow
- Configures locale decimal point and optional grouping data.
- Skips leading whitespace and sign, then handles special-text forms:
  - `inf` / `infinity`
  - `nan` and `nan(payload)`
- Detects optional hexadecimal mode via `0x` prefix; disables grouping in hex mode.
- Parses integer digits, fractional digits, and optional exponent while tracking:
  - total digits,
  - integer-digit count,
  - leading-zero span,
  - signed decimal/binary exponent.
- Validates grouping when requested and truncates parsing to the longest legal grouped prefix.
- Normalizes away insignificant leading/trailing zeros and adjusts exponent accordingly.
- Branches by base:
  - base 16: directly packs hex digits into mantissa limbs, then rounds.
  - base 10: converts integer digits to multiprecision form, possibly scales by powers of ten, and either:
    - finishes immediately if enough significant bits are already known,
    - or constructs a denominator and performs partial long division to obtain the required fractional bits.
- `round_and_return` handles subnormal shifting, tininess/underflow signaling, rounding according to active mode, possible mantissa carry-out, overflow detection, and final `MPN2FLOAT` conversion.

## Dependencies
- `quadmath-rounding-mode.h`
- `../printf/quadmath-printf.h` for GMP/internal definitions
- `../printf/fpioconst.h` for cached powers of ten
- `grouping.h`
- Standard locale, errno, fenv, math, and ctype/wctype facilities depending on narrow vs wide instantiation
- GMP helpers including `mpn_mul`, `mpn_mul_1`, `mpn_add_1`, `mpn_rshift`, `mpn_submul_1`

## Integration points
- Included as a template implementation by [`sources/gcc/libquadmath/strtod/strtoflt128.c`](../../../../../../sources/gcc/libquadmath/strtod/strtoflt128.c).
- Calls `MPN2FLOAT`, which maps to [`sources/gcc/libquadmath/strtod/mpn2flt128.c`](../../../../../../sources/gcc/libquadmath/strtod/mpn2flt128.c).
- Shares power-of-ten tables and GMP subset with the printf-side decimal conversion code.

## Risks
- This is the most complex file in the subset: parser correctness, locale correctness, MP arithmetic, and rounding all intersect.
- Narrow-character grouping validation is effectively disabled by `grouping.h`, so behavior differs between wide and narrow builds.
- Underflow/tininess behavior depends on both compile-time policy (`TININESS_AFTER_ROUNDING`) and runtime rounding mode.
- Partial-division logic is optimized to stop once enough bits are known; subtle mistakes can produce one-ulp errors without obvious structural failures.

## Test/build signals
- High-signal tests include:
  - decimal and hex boundary values,
  - extreme exponents,
  - NaN payload parsing,
  - locale decimal/grouping handling,
  - every supported rounding mode,
  - subnormal and halfway cases.
- Build depends on consistent template macro setup from the instantiating file and the vendored GMP primitives.
