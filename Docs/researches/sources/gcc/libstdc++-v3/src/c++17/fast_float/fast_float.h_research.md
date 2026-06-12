# Research: sources/gcc/libstdc++-v3/src/c++17/fast_float/fast_float.h

## Purpose
Embeds the upstream `fast_float` parser used by libstdc++ to implement fast, allocation-free decimal floating-point `from_chars` for supported IEEE formats. The header contains the parsing pipeline, integer arithmetic helpers, rounding logic, and public `fast_float::from_chars` APIs that `floating_from_chars.cc` integrates into `std::from_chars`.

## Important APIs/Data Structures
- Public API:
  - `parse_options`
  - `template<typename T> from_chars(...)`
  - `template<typename T> from_chars_advanced(...)`
- Core parsing structures:
  - `span<T>`
  - `value128`
  - `adjusted_mantissa`
  - `parsed_number_string`
  - `powers_template`
  - `stackvec` and `bigint` in the slower exact-rounding path
- Core helpers:
  - `leading_zeroes`, `_umul128` / `full_multiplication`
  - `parse_number_string`
  - `to_float`, `to_extended`, `digit_comp`, `round`, `round_down`
  - `detail::parse_infnan` and rounding-mode detection helpers
- Format traits via `binary_format<T>` specializations define mantissa bits, exponent ranges, and power-of-ten limits for each supported type.

## Control Flow
- The parser first scans characters into `parsed_number_string`, capturing sign, mantissa digits, decimal point location, exponent, truncation, and format validity.
- For common cases, it uses fast integer arithmetic and precomputed powers of ten to derive an `adjusted_mantissa` directly.
- If too many digits or edge rounding cases appear, it switches to the slower exact path using `bigint` arithmetic and digit-comparison logic.
- Final rounding and encoding happen through `to_float`/`to_extended` helpers specialized by `binary_format<T>`.
- The public `from_chars` entry points are thin adapters that set default options and forward into the parsing pipeline; `from_chars_advanced` allows a caller-controlled decimal point and format mask.

## Dependencies
- Requires standard types such as `std::chars_format` and `std::from_chars_result`.
- Expects `FLT_EVAL_METHOD` from `<cfloat>` and basic compiler/platform intrinsics for endianness, bit scans, and 128-bit multiply support.
- Uses `<cassert>` through `FASTFLOAT_DEBUG_ASSERT` unless libstdc++ overrides it.
- Contains architecture-specific branches for 32-bit vs 64-bit targets, MSVC intrinsics, and endianness handling.

## Integration Points
- Included directly inside `floating_from_chars.cc` within an anonymous namespace, with `FASTFLOAT_DEBUG_ASSERT` rebound to `__glibcxx_assert`.
- Libstdc++ extends the upstream machinery there by adding `binary_format` specializations and conversion helpers for 16-bit floating formats.
- The header is a vendored third-party component, so upstream structure and naming are intentionally preserved more than typical libstdc++ internal code.

## Risks
- This is a large, performance-oriented header with duplicated sections and many low-level invariants; changes can easily affect correctness in rare rounding cases.
- Architecture-specific multiplication and endianness code are portability hotspots.
- Because it is vendored third-party logic, local edits increase future merge difficulty with upstream `fast_float`.

## Test/Build Signals
- Used only when `floating_from_chars.cc` enables `USE_LIB_FAST_FLOAT`, which requires IEEE binary32/binary64 support and a sufficiently wide integer type.
- Decimal `std::from_chars` tests for `float`, `double`, and adapted 16-bit float formats exercise this header indirectly.
- Correctness signals are especially tied to boundary-value, subnormal, overflow, underflow, and round-to-even test cases rather than broad functional smoke tests.
