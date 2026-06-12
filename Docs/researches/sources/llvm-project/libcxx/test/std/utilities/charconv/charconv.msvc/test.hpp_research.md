# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/test.hpp

## Purpose

This header defines shared data types and special floating constants for the MSVC charconv test suite. It is the common schema used by the table headers consumed from `test.cpp`.

## Important APIs/Data Structures

It defines `float_inf`, `float_nan`, `float_nan_payload`, `double_inf`, `double_nan`, and `double_nan_payload`. Fixture types are `FloatFromCharsTestCase`, `FloatToCharsTestCase`, `FloatPrecisionToCharsTestCase`, `DoubleFromCharsTestCase`, `DoubleToCharsTestCase`, and `DoublePrecisionToCharsTestCase`.

## Control Flow

There is no runtime control flow. The header supplies constexpr constants and aggregate structs. Other headers instantiate arrays of these structs, and `test.cpp` loops over those arrays.

## Dependencies

It includes `<charconv>`, `<cstddef>`, `<limits>`, and `<system_error>`. The NaN payload constants use compiler builtins `__builtin_nanf` and `__builtin_nan`, so the test assumes compiler support for those intrinsics in libc++ test environments.

## Integration Points

Every MSVC charconv fixture in this directory includes or relies on this schema. `test.cpp` uses the `correct_idx`, `correct_ec`, and `correct_value` fields for `from_chars`, and `fmt`, `precision`, and `correct` fields for `to_chars`.

## Risks

Changing the struct layout would require coordinated updates across many generated fixture headers. NaN payload behavior is implementation-sensitive; the tests usually compare NaN output text or parsed bit patterns through harness logic rather than semantic equality.

## Test/Build Signals

Compilation of `test.pass.cpp` is the main signal for this header. Failures usually show as fixture type mismatches, missing constants, or downstream assertion failures when the table data no longer matches the expected schema.
