# Research: sources/llvm-project/libc/src/__support/str_to_float.h

## Purpose
Implements shared libc/libc++ backend logic for parsing character and wide-character strings into floating-point values, including decimal numbers, hexadecimal numbers, infinities, NaNs, rounding modes, overflow, and underflow.

## Important APIs/Data Structures
Key types are `ExpandedFloat<T>` for mantissa plus biased exponent and `FloatConvertReturn<T>` for converted value plus errno. Important functions include `strtofloatingpoint<T, CharType>()`, `decimal_string_to_float()`, `hexadecimal_string_to_float()`, `decimal_exp_to_float()`, `binary_exp_to_float()`, `strtonan()`, and helpers for NaN payload parsing.

## Control Flow
Parsing starts by skipping whitespace, reading an optional sign, then choosing decimal/hex numeric parsing or special tokens `nan`, `inf`, and `infinity`. Decimal conversion tries Clinger's fast path, then Eisel-Lemire, then high-precision decimal fallback. Hexadecimal conversion parses a base-16 mantissa, converts exponent units to base 2, and rounds through `binary_exp_to_float()`. The active floating-point rounding mode is mapped into an internal `RoundDirection`, adjusted for sign.

## Dependencies
Depends on errno macros, `FPBits`, rounding-mode helpers, character classification, `detailed_powers_of_ten`, `HighPrecisionDecimal`, integer parsing, `StrToNumResult`, `UInt128`, and wchar character helpers.

## Integration Points
This is the backend for public `strtof`, `strtod`, `strtold`, wide variants, and libc++ shared conversion logic. It also relies on platform long-double configuration macros to select 64-bit, x87 80-bit, IEEE 128-bit, or double-double constants.

## Risks
The highest-risk areas are rounding-mode exactness, truncated mantissas, subnormal boundaries, long-double format variations, NaN payload acceptance, and overflow/underflow errno behavior. The file is shared with libc++, so new dependencies or interface changes can break non-libc build environments.

## Test/Build Signals
Strong tests should include decimal and hex halfway cases, directed rounding, subnormal min/max, overflow to infinity, underflow to zero, NaN payload grammar, `inf` token lengths, wide-character parsing, and all configured long-double formats. Build signals include compile configurations that disable individual fast paths and force fallback conversion.
