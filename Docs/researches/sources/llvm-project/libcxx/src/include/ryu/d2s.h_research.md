# Research: sources/llvm-project/libcxx/src/include/ryu/d2s.h

## Purpose

`d2s.h` is the narrow declaration header for libc++'s Ryu double-to-string path used by floating-point `std::to_chars`. It publishes double-specific binary layout constants and the `__d2s_buffered_n()` entry point that converts finite `double` values into decimal text for the supported `chars_format` modes.

## Important APIs and Data Structures

- `__DOUBLE_MANTISSA_BITS`, `__DOUBLE_EXPONENT_BITS`, and `__DOUBLE_BIAS` describe IEEE-754 double layout.
- `__DOUBLE_POW5_INV_BITCOUNT` and `__DOUBLE_POW5_BITCOUNT` define bit widths expected by Ryu's cached power-of-five arithmetic.
- `__d2s_buffered_n(char* _First, char* _Last, double __f, chars_format _Fmt)` returns `to_chars_result` and writes into the caller-provided buffer.

## Control Flow

This header has no executable conversion logic. It sets constants in namespace `std`, declares the conversion function, and relies on implementation files and shared Ryu helpers to perform classification, cached-power multiplication, rounding, and digit emission.

## Dependencies

The file includes `<__config>` for libc++ namespace and ABI macros. Its declaration depends on `to_chars_result` and `chars_format` being available through including translation units, normally via `ryu.h` or the floating-point charconv implementation.

## Integration Points

`ryu.h` includes this header and dispatches `double` calls from `_Floating_to_chars_ryu()` to `__d2s_buffered_n()`. `to_chars_floating_point.h` uses that dispatcher after it has handled sign bits, infinities, and NaNs.

## Risks

The constants must match IEEE-754 binary64 and the generated tables in `d2s_full_table.h`; mismatches can cause wrong shortest representations or rounding failures. The header intentionally preserves upstream Ryu formatting style, so broad reformatting can make future imports harder to audit.

## Test and Build Signals

Useful build signals are successful libc++ charconv builds on targets using the Ryu path. Runtime signals include double `to_chars` round-trip tests, boundary cases around subnormals and powers of ten, format-specific `chars_format` checks, and buffer-too-small cases returning `errc::value_too_large`.
