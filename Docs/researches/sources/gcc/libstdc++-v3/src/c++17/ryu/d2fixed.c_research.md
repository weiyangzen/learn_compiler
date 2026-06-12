# Research: sources/gcc/libstdc++-v3/src/c++17/ryu/d2fixed.c

## Purpose
This file is the embedded Ryu backend for converting IEEE double-precision values into fixed-point and scientific decimal text with a requested precision. It specifically exports `d2fixed_buffered_n` and `d2exp_buffered_n`, which libstdc++ uses from `floating_to_chars.cc`.

## Important APIs/data structures
- Constants define IEEE double layout and table sizing:
  `DOUBLE_MANTISSA_BITS`, `DOUBLE_EXPONENT_BITS`, `DOUBLE_BIAS`, `POW10_ADDITIONAL_BITS`.
- Multiplication/modulo helpers:
  `umul256`, `umul256_hi`, `uint128_mod1e9`, `mulShift_mod1e9`, with alternate implementations depending on `HAS_UINT128` and `HAS_64_BIT_INTRINSICS`.
- Decimal assembly helpers:
  `append_n_digits`, `append_d_digits`, `append_c_digits`, `append_nine_digits`.
- Table-index helpers:
  `indexForExponent`, `pow10BitsForIndex`, `lengthForIndex`.
- Exported conversion routines:
  `int d2fixed_buffered_n(double d, uint32_t precision, char* result)`
  `int d2exp_buffered_n(double d, uint32_t precision, char* result, int* exp_out)`

## Control flow
Both exported functions start by reading raw bits with `double_to_bits`, extracting sign, mantissa, and exponent, rejecting NaN/infinity/zero via `__builtin_abort`, and converting the binary value into `m2 * 2^e2` form.

`d2fixed_buffered_n` writes the whole-number part first when `e2 >= -52`, using split power-of-ten tables and `mulShift_mod1e9` to emit 9-digit blocks. It then writes a decimal point when needed and handles fractional digits when `e2 < 0`, again in 9-digit blocks. The last block applies round-to-nearest-even logic: if the truncated digit is 5, it checks whether the discarded tail is exactly halfway using `multipleOfPowerOf2`; then it propagates carries backward across digits and possibly across the decimal point or sign.

`d2exp_buffered_n` builds scientific notation. It increments the requested precision to account for the leading significand digit, scans blocks until it finds the first non-zero digits, derives the decimal exponent, writes either the leading digit or `d.ddd` prefix, then continues filling significant digits from the positive or negative exponent path. It applies similar round-to-nearest-even logic, optionally returns the decimal exponent through `exp_out`, and finally appends the `e±dd[d]` suffix.

Throughout, the code relies on precomputed split power-of-ten tables such as `POW10_SPLIT`, `POW10_SPLIT_2`, `POW10_OFFSET`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`, which are expected from surrounding Ryu includes.

## Dependencies
- Depends on surrounding Ryu environment for:
  `double_to_bits`, `decimalLength9`, `DIGIT_TABLE`, `POW10_SPLIT*` tables, `multipleOfPowerOf2`, `multipleOfPowerOf5`, `mod1e9`, `umul128`, `shiftright128`, and integer typedef/macros.
- Uses conditional compilation for `HAS_UINT128`, `HAS_64_BIT_INTRINSICS`, `RYU_DEBUG`, and compiler-specific `%` workarounds for Clang.
- Requires C library routines such as `memcpy`, `memset`, and `__builtin_abort`.

## Integration points
- Included directly into `floating_to_chars.cc` inside the internal `ryu` namespace.
- Supplies the fixed/scientific precision backends used by `__floating_to_chars_shortest` and `__floating_to_chars_precision` for `float`/`double`.
- Shares helper expectations with `common.h` and other Ryu table/intrinsic headers bundled beside it.

## Risks
- The file is not a standalone library unit; it assumes a very specific include order and macro environment from the embedding translation unit.
- NaN, infinity, and zero are treated as impossible and abort, so callers must pre-filter special values correctly.
- Correctness depends on delicate block arithmetic, table offsets, and tie-to-even rounding logic; small changes can cause silent textual mismatches.
- Multiple arithmetic backends (`uint128`, intrinsics, fallback) create platform-specific behavior and performance differences.

## Test/build signals
- `RYU_DEBUG` adds extensive trace printing, indicating this file is expected to be debugged through internal numeric traces when needed.
- Assertions constrain valid shift ranges and implicit arithmetic assumptions.
- Separate code paths for `HAS_UINT128` and `HAS_64_BIT_INTRINSICS` imply build coverage must exercise more than one backend to gain confidence.
