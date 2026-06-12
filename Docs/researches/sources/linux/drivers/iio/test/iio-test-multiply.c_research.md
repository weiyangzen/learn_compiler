# Research: sources/linux/drivers/iio/test/iio-test-multiply.c

## Purpose
This KUnit suite validates `iio_multiply_value()`, which converts common IIO value formats to an integer after applying a signed 64-bit multiplier.

## Important APIs/Data Structures
- Helper test functions run the same scenarios with positive and negative multipliers.
- Covered formats include `IIO_VAL_INT`, `IIO_VAL_INT_PLUS_MICRO`, `IIO_VAL_INT_PLUS_NANO`, `IIO_VAL_FRACTIONAL`, and `IIO_VAL_FRACTIONAL_LOG2`.
- Expected values use `div_s64()` or shifts to mirror integer conversion rules.
- `iio_multiply_test_suite` registers the KUnit suite.

## Control Flow
Each case calls `iio_multiply_value()`, asserts the returned IIO type is `IIO_VAL_INT`, and checks the integer result. The suite runs four grouped test cases covering integer, fixed-point, fractional, and log2 fractional inputs.

## Dependencies
The file depends on KUnit, `<linux/iio/consumer.h>` for the helper API, math64 helpers, and common integer types. It is selected by `CONFIG_IIO_MULTIPLY_KUNIT_TEST`.

## Integration Points
The helper is used by IIO consumers that need scaled integer values from provider channel formats. These tests protect conversion semantics for both positive and negative values.

## Risks
The tests do not cover overflow saturation or error paths if helper behavior changes to reject values. The expected formulas intentionally mirror implementation style, so they may miss a shared conceptual mistake in rounding policy.

## Test/Build Signals
KUnit should report the `iio-multiply` suite passing. Failing cases identify format-specific multiplication or sign-handling regressions.
