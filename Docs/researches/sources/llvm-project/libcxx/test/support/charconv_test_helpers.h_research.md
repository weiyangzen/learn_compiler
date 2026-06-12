# Research: sources/llvm-project/libcxx/test/support/charconv_test_helpers.h

## Purpose
Centralizes helpers for integer and floating `std::to_chars` and `std::from_chars` tests, including type-list generation, narrowing checks, round-trip validation, and buffer-boundary checks.

## Important APIs/data structures
`is_non_narrowing`, `_fits_in`, and `fits_in<X>` decide whether a source value can be represented as a target type. `to_chars_test_base<X>` tests exact expected output, buffer-too-small behavior, untouched trailing bytes, and reverse parsing. `roundtrip_test_base<X>` validates successful and out-of-range parse results. `type_list`, `type_concat`, `concat_t`, `concat`, `all_signed`, `all_unsigned`, `integrals`, and `all_floats` support compile-time test expansion. `run<Fn>(type_list<Ts...>)` invokes a functor for every type.

## Control flow
Tests first skip values that do not fit, then exercise too-small and full buffers. Round-trip tests preserve an initial sentinel value and assert either successful conversion or the correct `std::errc` on overflow or invalid unsigned parsing.

## Dependencies
Requires C++11. Uses `<charconv>`, numeric limits, C conversion functions, `<cerrno>`, and `test_macros.h`, with optional `__int128` handling.

## Integration points
Included by libc++ charconv tests to reduce repetitive cases across signed, unsigned, and extended integer types.

## Risks
For 128-bit values, the fallback may use `from_chars` itself when C conversion cannot represent the value, so those checks are less independent. Constant evaluation paths avoid C library conversion.

## Test/build signals
Assertions validate pointer positions, error codes, output bytes, and parsed values. Build signals include C++ standard guards and optional 128-bit feature branches.
