# Research: sources/llvm-project/libcxx/src/include/to_chars_floating_point.h

## Purpose

`to_chars_floating_point.h` implements libc++'s internal floating-point `std::to_chars` dispatcher for `float` and `double`. It handles signs, infinities, NaNs, hexadecimal formatting, general-precision selection, and delegation to Ryu decimal shortest/fixed/scientific routines.

## Important APIs and Data Structures

- `_Floating_type_traits<float>` and `_Floating_type_traits<double>` define mantissa, exponent, masks, biases, and unsigned bit-cast types.
- `__itoa::_Charconv_digits` supplies lowercase digit characters through base 36 for hex output.
- `_Floating_to_chars_hex_precision()` formats hexadecimal floating output with requested precision and round-to-even behavior.
- `_Floating_to_chars_hex_shortest()` formats trimmed hexadecimal output without precision.
- `_General_precision_tables<float>` and `_General_precision_tables<double>` hold generated bit-pattern thresholds for choosing fixed versus scientific notation under `chars_format::general`.
- `_Floating_to_chars_general_precision()` implements general precision by table lookup, Ryu fixed/scientific formatting into a local buffer, zero trimming, and final copy.
- `_Floating_to_chars_overload` distinguishes plain, format-only, and format-plus-precision public overload shapes.
- `_Floating_to_chars()` is the main internal dispatcher.

## Control Flow

The main dispatcher validates the format for non-plain overloads, bit-casts the input, emits and strips a leading minus sign, and handles exponent-all-ones values as `inf`, `nan`, `nan(ind)`, or `nan(snan)`. Finite values then branch by overload: plain calls Ryu shortest, format-only sends hex to the shortest hex formatter or other formats to Ryu, and precision overloads dispatch to scientific, fixed, general, or hex precision helpers.

Hex precision formatting extracts IEEE mantissa and exponent bits, restores or omits the implicit bit, computes the unbiased binary exponent, performs one buffer-size check, optionally rounds dropped hexits, writes the leading hexit, fractional hexits, and `p+/-` exponent. Hex shortest special-cases zero, emits a normal or subnormal leading hexit, trims trailing zero hexits from the fraction, and appends the binary exponent.

General precision normalizes the C-style precision rules, uses generated threshold tables to compute the scientific exponent `X`, chooses fixed when `P > X >= -4`, formats into a bounded local buffer with Ryu fixed or scientific precision, trims trailing fractional zeros and a trailing decimal point, and copies significand plus optional exponent to the output range.

## Dependencies

The file includes libc++ algorithm, iterator, assertion, functional, and config headers, plus `<bit>`, `<cfloat>`, and `<climits>`. It depends on `include/ryu/ryu.h` for Ryu decimal helpers and on charconv types such as `to_chars_result`, `chars_format`, and `errc`.

## Integration Points

This header sits behind libc++ public floating-point `std::to_chars` overloads. It integrates with Ryu declarations in `ryu.h`, float/double conversion functions in `f2s.h` and `d2s.h`, fixed/scientific helpers from `d2fixed.h`, and libc++ integer `to_chars` for printing hexadecimal exponents.

## Risks

Bit masks and exponent math are tightly coupled to IEEE-754 binary32/binary64. General-format threshold tables are generated data; stale or corrupted values can misselect fixed versus scientific notation only near rounding boundaries. Buffer-size calculations must account for very large precision without overflow. NaN spelling intentionally follows UCRT-compatible cases, so changing it can affect conformance and ABI-visible behavior.

## Test and Build Signals

Build signals include successful charconv builds in C++ modes that support `std::bit_cast` in libc++ internals and all target/compiler branches used by Ryu. Test signals include public `to_chars` coverage for all overloads, negative values, signed zero, infinities, quiet/signaling NaNs, hex precision rounding, general precision boundaries near powers of ten, zero trimming, subnormal extremes, maximum finite values, and buffer-too-small behavior.
