# Research: sources/gcc/libquadmath/printf/printf_fp.c

## Purpose
Implements decimal-style `%Qe`, `%Qf`, `%Qg`, `%QE`, `%QF`, and `%QG` formatting for `__float128` values in libquadmath. It is the heavy-duty formatter used by `quadmath_snprintf` and the glibc printf-hook registration path.

## Important APIs/data structures
- `int __quadmath_printf_fp(struct __quadmath_printf_file *fp, const struct printf_info *info, const void *const *args)`: main entry point.
- `mpn_extract_flt128(...)`: external helper that decomposes `__float128` into GMP-style limbs plus exponent/sign.
- `struct __quadmath_printf_file`: abstract output sink shared with the rest of the printf subsystem.
- `struct printf_info`: carries width, precision, flags, grouping, wide-output, and specifier selection.
- GMP limb arrays managed through `MPN_VAR`, `MPN_ASSIGN`, `MPN_GE`, with helpers such as `mpn_mul`, `mpn_divmod`, `mpn_lshift`, `mpn_rshift`, `mpn_mul_1`.
- Local helpers `guess_grouping` and `group_number` implement locale thousands-group insertion.
- Inline nested helper `hack_digit()` repeatedly emits the next decimal digit by manipulating the current fraction/scale state.

## Control flow
- Resolves locale decimal point and optional grouping separators.
- Copies the `__float128` argument and short-circuits `NaN` / `Inf` handling with sign-aware width padding.
- Extracts mantissa/exponent via `mpn_extract_flt128`, allocates temporary limb buffers with `alloca`, and chooses one of three normalization paths:
  - large positive exponents: build an integer-scale representation against cached powers of ten,
  - negative exponents: multiply by powers of ten to bring fractional values into a convenient range,
  - small nonnegative exponents: directly shift the extracted mantissa.
- Chooses formatting mode based on the final specifier:
  - `e`/`E`: one integer digit and fixed fractional precision,
  - `f`: integer digits plus fixed fractional precision,
  - `g`/`G`: dynamic switch between `e` and `f`, suppressing insignificant trailing zeros unless `#` is set.
- Generates digits into a temporary wide buffer using `hack_digit()`.
- Performs rounding using `get_rounding_mode()` / `round_away()` when `fenv` support is enabled, including carry propagation that can change exponent or force `%g` from fixed to exponential form.
- Removes trailing zeros, applies locale grouping if requested, appends exponent text for non-`f` modes, converts wide buffer to multibyte when needed, optionally rewrites digits through `_i18n_number_rewrite`, then writes through the abstract sink.

## Dependencies
- Internal headers: `quadmath-printf.h`, `fpioconst.h`, optionally `quadmath-rounding-mode.h` and `_i18n_number.h`.
- GMP internals through `gmp-impl.h` transitively from the printf header.
- Locale APIs: `nl_langinfo`, `localeconv`, wide-character variants.
- Memory utilities: `alloca`, `malloc`, `free`, `memcpy`, `memmove`.
- Floating helpers: `isnanq`, `isinfq`, `fabsq`, and the internal `ieee854_float128` union from `quadmath-imp.h`.

## Integration points
- Called by [`sources/gcc/libquadmath/printf/quadmath-printf.c`](../../../../../../sources/gcc/libquadmath/printf/quadmath-printf.c) for `%Qe/%Qf/%Qg`.
- Shares sink abstractions and flag structures with [`sources/gcc/libquadmath/printf/quadmath-printf.h`](../../../../../../sources/gcc/libquadmath/printf/quadmath-printf.h).
- Consumes cached decimal power tables from `fpioconst.h`, so table layout changes affect scaling logic here.
- Locale grouping behavior overlaps conceptually with `strtod/grouping.h`, but on the output side.

## Risks
- Very branchy normalization and rounding logic makes precision regressions easy, especially around `%g`, denormals, and carry chains that change exponent class.
- Uses large stack `alloca` regions sized from exponent magnitude; extremely large exponents are bounded by format constraints, but stack pressure remains a maintenance concern.
- Multibyte locale handling is split across narrow and wide code paths; separator or decimal-point mismatches can corrupt output width calculations.
- Several paths assume GNU MP internal semantics and exact limb widths.

## Test/build signals
- No standalone tests are embedded here; confidence comes from libquadmath printf regression coverage and glibc-derived behavior.
- Build-time signals include successful resolution of `fenv`, locale, GMP-style limb helpers, and `fpioconst.h`.
- `%Qe/%Qf/%Qg` correctness depends on integration with `quadmath_snprintf` and, when enabled, the glibc printf hook registration layer.
