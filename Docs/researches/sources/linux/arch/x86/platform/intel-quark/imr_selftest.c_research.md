# Research: sources/linux/arch/x86/platform/intel-quark/imr_selftest.c

## Purpose
This file provides a boot-time self-test for the Quark IMR API, validating overlap checks, invalid-size rejection, simple setup, and teardown behavior.

## Important APIs/Data Structures
- `imr_self_test()` runs a fixed sequence of API calls against `imr_add_range()` and `imr_remove_range()`.
- `imr_self_test_result()` prints pass/fail results and warns on failure.
- The test reuses kernel text/rodata addresses from `_text` and `__end_rodata` to probe overlap logic.

## Control Flow
- `imr_self_test_init()` runs at `device_initcall` and only executes tests on matched Quark CPUs.
- The test sequence checks zero-size rejection, exact and partial overlap rejection, forbidden access-all-at-zero behavior, valid 1 KiB CPU-only regions, teardown, and a simple 2 KiB region lifecycle.

## Dependencies
- Depends on the IMR core API being available and initialized.
- Uses the same Quark CPU match table approach as the main driver.

## Integration Points
- This is a debug/validation companion to `imr.c`, not a standalone feature path.

## Risks
- Because it mutates IMR state, it is appropriate only for debug-oriented builds.
- Failures are logged and warned but do not create a rich recovery path.

## Test/Build Signals
- Built only with `CONFIG_DEBUG_IMR_SELFTEST`.
- Pass/fail log lines are the explicit runtime output.
