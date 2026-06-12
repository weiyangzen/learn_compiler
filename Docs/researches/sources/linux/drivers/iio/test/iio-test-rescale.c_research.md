# Research: sources/linux/drivers/iio/test/iio-test-rescale.c

## Purpose
This KUnit file tests IIO rescale conversion helpers across a large table of scale and offset scenarios, including small fractions, signs, and multiple IIO value formats.

## Important APIs/Data Structures
- `struct rescale_tc_data` describes each table-driven test case with rescale numerator/denominator/offset, source-channel values, source format, and expected strings.
- `scale_cases[]` contains representative and precision-sensitive scale conversions.
- Additional offset cases in the file validate offset propagation and formatting.
- The tests use IIO rescale helpers from `<linux/iio/afe/rescale.h>` and formatting through IIO core helpers.

## Control Flow
KUnit iterates table entries, applies rescale calculations to synthetic source-channel values, formats the result, and compares it with expected strings. Cases are structured to exercise different source `IIO_VAL_*` encodings and rescale ratios.

## Dependencies
The file depends on KUnit, IIO core, the IIO AFE rescale helper, GCD and overflow helpers. It is built by `CONFIG_IIO_RESCALE_KUNIT_TEST`, which depends on `IIO_RESCALE`.

## Integration Points
The suite guards the conversion contract for drivers using the IIO rescale AFE layer, where exact sysfs scale and offset strings are user-visible ABI.

## Risks
The expected values are exact strings, which is appropriate for ABI but can require deliberate updates if rounding policy changes. Table-driven coverage is broad but still limited to enumerated examples. Very large values and all overflow boundaries may not be covered.

## Test/Build Signals
Passing `IIO_RESCALE_KUNIT_TEST` indicates helper conversions still match the documented expectations. Failures generally point to precision, sign, reduction, or formatting regressions.
