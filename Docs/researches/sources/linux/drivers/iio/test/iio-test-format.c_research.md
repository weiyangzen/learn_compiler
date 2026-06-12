# Research: sources/linux/drivers/iio/test/iio-test-format.c

## Purpose
This KUnit suite verifies `iio_format_value()` output for the main IIO value return formats.

## Important APIs/Data Structures
- `IIO_TEST_FORMAT_EXPECT_EQ()` checks both returned length and formatted string.
- Test cases cover `IIO_VAL_INT`, `IIO_VAL_INT_PLUS_MICRO`, `IIO_VAL_INT_PLUS_MICRO_DB`, `IIO_VAL_INT_PLUS_NANO`, `IIO_VAL_FRACTIONAL`, `IIO_VAL_FRACTIONAL_LOG2`, `IIO_VAL_INT_MULTIPLE`, and `IIO_VAL_INT_64`.
- `iio_format_test_cases[]` and `iio_format_test_suite` register the KUnit suite.

## Control Flow
Each test allocates a PAGE_SIZE buffer with KUnit-managed memory, calls `iio_format_value()` with selected values, and asserts exact string output. The KUnit suite runs all cases when the module or built-in test is loaded.

## Dependencies
The file depends on KUnit and IIO core formatting declarations from `<linux/iio/iio.h>`. It is built by `CONFIG_IIO_FORMAT_KUNIT_TEST`.

## Integration Points
The suite directly guards the sysfs formatting contract used by IIO drivers. The Makefile disables the structleak plugin for this object, which is relevant because tests intentionally inspect exact buffer output.

## Risks
Exact string comparisons are useful but brittle if formatting policy intentionally changes. The tests focus on representative values and edge integer limits, not every possible denominator or invalid `vals` count. Buffer sizing assumes PAGE_SIZE is enough for all expected strings.

## Test/Build Signals
KUnit should report the `iio-format` suite passing. Failures show a precise mismatch in return length or output string and typically indicate a formatting ABI regression.
