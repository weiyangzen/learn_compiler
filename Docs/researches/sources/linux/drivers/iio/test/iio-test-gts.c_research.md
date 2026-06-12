# Research: sources/linux/drivers/iio/test/iio-test-gts.c

## Purpose
This KUnit suite tests the IIO gain-time-scale helper used by light sensors to map hardware gain, integration time, and scale values.

## Important APIs/Data Structures
- Global `struct iio_gts gts` is initialized for many tests with unsorted gain/time tables.
- `gts_test_gains[]` and `gts_test_itimes[]` define gain selectors, integration-time selectors, and multipliers.
- Helper macros such as `GAIN_SCALE_GAIN()` and `GAIN_SCALE_ITIME_US()` build table entries.
- Tests exercise `devm_iio_init_iio_gts()` and lookup/conversion helpers such as gain-for-scale and scale-table generation APIs.

## Control Flow
Tests create a KUnit device, initialize an `iio_gts` instance, and then issue helper calls with expected success or failure. Invalid initialization tests cover negative values and multiplication overflow. Lookup tests verify scale-to-gain and gain/time adjustment behavior against hand-calculated expectations.

## Dependencies
The file depends on KUnit device support, IIO GTS helper declarations, IIO types, and device-managed allocation. It is built by `CONFIG_IIO_GTS_KUNIT_TEST`, which selects `IIO_GTS_HELPER`.

## Integration Points
The suite validates helper behavior consumed by sensor drivers that expose scale and integration-time controls. It also checks that device-managed initialization and cleanup work under KUnit's fake device environment.

## Risks
The test tables are synthetic; they cover sorting and edge cases but cannot prove every real sensor table. Shared global `gts` requires tests to reinitialize carefully. If helper APIs are refactored, many exact expected values may need coordinated updates.

## Test/Build Signals
The `iio-gts` KUnit suite should pass with `CONFIG_IIO_GTS_KUNIT_TEST`. Failures usually indicate helper math regressions, validation-rule changes, or assumptions about sorted versus unsorted input tables.
