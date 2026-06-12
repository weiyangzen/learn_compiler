# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/float_to_chars_test_cases.hpp

## Purpose

This header is a data fixture for the MSVC-derived libc++ `<charconv>` floating-output tests. It enumerates `float` values, `std::chars_format` modes, and expected spellings for shortest `std::to_chars` output, including Ryu-derived boundary and regression cases.

## Important APIs/Data Structures

The central object is `inline constexpr FloatToCharsTestCase float_to_chars_test_cases[]`. Each entry uses the `FloatToCharsTestCase` structure from `test.hpp`: `value`, `fmt`, and `correct`. It covers `chars_format::scientific`, `fixed`, `general`, `hex`, and `chars_format{}` for the overload without an explicit format.

## Control Flow

This file has no executable control flow. `test.cpp` includes it, iterates `float_to_chars_test_cases`, maps `chars_format{}` to the plain `to_chars(first,last,value)` overload, and otherwise calls `to_chars(first,last,value,fmt)`. The common harness then tests exact output and buffer-boundary behavior.

## Dependencies

It includes `<charconv>` and `test.hpp`, which supplies `float_inf`, `float_nan`, `float_nan_payload`, and the fixture type. The expected strings are tied to libc++/MSVC formatting conventions for infinities, NaNs, exponent width, rounding, and hexadecimal notation.

## Integration Points

The fixture is consumed only through the MSVC charconv aggregate test in `test.cpp`, which is itself included by `test.pass.cpp`. It complements larger precision fixtures and `floating_point_test_cases.hpp` by focusing on shortest `float` output.

## Risks

Small textual changes can alter the contract for shortest-roundtrip formatting. Special NaN spellings such as negative quiet NaN are implementation-sensitive. Ryu-derived cases exercise hard rounding boundaries, so replacing literals or expected strings risks masking conversion regressions.

## Test/Build Signals

The signal is successful compilation and execution of `charconv.msvc/test.pass.cpp` in supported configurations. Failures appear as assertion failures from `test_common_to_chars`, usually identifying incorrect output, incorrect `to_chars_result`, or buffer overrun/underrun behavior.
