# Research: sources/llvm-project/libcxx/src/include/from_chars_floating_point.h

## Purpose
This header implements libc++ internal parsing for floating-point `std::from_chars`, including decimal, hexadecimal, infinity, and NaN inputs. It adapts shared LLVM libc string-to-float routines to libc++'s `__from_chars_result` interface and standard `chars_format` rules.

## Important APIs and Data Structures
Key APIs include `__from_chars_floating_point_inf`, `__from_chars_floating_point_nan`, `__parse_fractional_hex_constant`, `__parse_exponent`, `__merge_exponents`, `__calculate_result`, `__from_chars_floating_point_hex`, `__parse_fractional_decimal_constant`, `__from_chars_floating_point_decimal`, and `__from_chars_floating_point_impl`.

The main helper records are `__fractional_constant_result<T>` with offset, mantissa, exponent, truncation, and validity fields, and `__exponent_result` with offset, value, and presence. Conversion uses `_Floating_type_traits`, LLVM libc `FPBits`, `ExpandedFloat`, `binary_exp_to_float`, `decimal_exp_to_float`, and integer parsing helpers.

## Control Flow
The top-level implementation rejects empty input, consumes an optional minus sign, dispatches `inf`/`infinity` and `nan(...)` case-insensitively, then chooses hex or decimal parsing from `chars_format`.

Fractional parsing scans digits and one optional decimal point, accumulates mantissa until a type-based threshold, adjusts a base-2 or base-10 exponent for fractional digits, and marks truncation when dropped nonzero digits are seen. Exponent parsing recognizes `e` or `p`, optional sign through the shared integer parser, and reports whether the exponent was present. Decimal scientific mode rejects values without an exponent; fixed mode intentionally ignores a possible exponent per the LWG3456 behavior documented in the file.

The conversion stage merges fractional and explicit exponents with saturation, calls shared LLVM libc conversion routines with nearest rounding, maps ERANGE to `result_out_of_range`, builds final bits through `FPBits`, and clears out-of-range for nonzero subnormal values.

## Dependencies
The header depends on `<charconv>`, `<concepts>`, `<limits>`, `<cctype>`, libc++ assertion/config headers, `to_chars_floating_point.h`, and shared LLVM libc headers `fp_bits.h`, `str_to_float.h`, and `str_to_integer.h`.

## Integration Points
The public floating-point `std::from_chars` implementation can call `__from_chars_floating_point_impl` for `float`, `double`, and other supported floating types. It must match the pointer-offset and error-code conventions of libc++'s `__from_chars_result`.

## Risks
Parsing must preserve the standard's no-leading-plus and no-leading-whitespace behavior while allowing cases like `-.0`. Locale-sensitive C classification functions are used on input bytes; callers expect the default C-locale charconv behavior. Mantissa truncation and exponent saturation affect rounding near boundaries. The code deliberately treats subnormal ERANGE differently from LLVM libc to satisfy C++ `from_chars` value-modification rules.

## Test and Build Signals
Tests should cover empty input, sign-only input, decimal fixed/scientific/general formats, missing mandatory scientific exponent, fixed format with ignored exponent, hex floats with `p` exponent, mantissa truncation and rounding, overflow, underflow to zero, subnormal values, infinities, NaNs with payload-like character sequences, unsupported NaN/infinity types, pointer offsets, and value preservation on errors.
