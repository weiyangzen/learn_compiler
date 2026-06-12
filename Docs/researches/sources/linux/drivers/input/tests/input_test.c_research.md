# Research: sources/linux/drivers/input/tests/input_test.c

## Purpose

This file defines a KUnit suite for selected Linux input core behavior. It creates a virtual input device per test and validates polling setup, timestamp handling, input device ID matching, and exclusive grabs.

## Important APIs/Data Structures

The suite uses `struct input_dev`, `struct input_device_id`, `struct input_handle`, and `struct input_handler`. KUnit entry points are `input_test_init()`, `input_test_exit()`, the individual `KUNIT_CASE()` functions, and `kunit_test_suite(input_test_suite)`.

Tested input APIs include `input_allocate_device()`, `input_register_device()`, `input_unregister_device()`, `input_setup_polling()`, `input_set_poll_interval()`, `input_get_poll_interval()`, `input_get_timestamp()`, `input_set_timestamp()`, `input_match_device_id()`, `input_grab_device()`, `input_release_device()`, `input_get_device()`, and `input_put_device()`.

## Control Flow

Each test initializes a registered virtual input device with bus/vendor/product/version IDs and left/right button capabilities. The polling test verifies `input_get_poll_interval()` fails before setup, installs a poll callback, sets an interval, and reads it back. The timestamp test verifies the default monotonic timestamp is valid and that an explicitly set timestamp is returned. The match test toggles matching flags and values to confirm positive and negative cases. The grab test verifies a second grab fails while one handle owns the device and succeeds after release.

## Dependencies

The file depends on KUnit, the input core, ktime helpers, and the config/build support that includes the tests directory.

## Integration Points

The suite integrates with KUnit as `input_core`. It exercises core input APIs directly rather than through a hardware driver, so failures indicate regressions in shared input infrastructure.

## Risks

The tests cover only a narrow subset of input core behavior. The grab test creates stack-allocated handler and handle structures, so it relies on the tested APIs not retaining them beyond the checked operations. Tests that register devices can leave state behind if init/exit ordering regresses.

## Test/Build Signals

Build coverage is controlled by `CONFIG_INPUT_KUNIT_TEST`. Runtime signal is a passing `input_core` KUnit suite with cases `input_test_polling`, `input_test_timestamp`, `input_test_match_device_id`, and `input_test_grab`.
