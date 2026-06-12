# Research: sources/linux/drivers/clk/clk-fixed-rate_test.c

## Purpose
Contains KUnit coverage for the generic fixed-rate clock implementation, validating basic rate, accuracy, parent relationships, and OF-based registration behavior.

## Important APIs/data structures
- `struct clk_hw_fixed_rate_kunit_params` packages inputs for managed test registration through `__clk_hw_register_fixed_rate()`.
- Helper resources `clk_hw_register_fixed_rate_kunit_init()` and `clk_hw_register_fixed_rate_kunit_exit()` automatically register and unregister clocks for each test.
- Test cases exercise `clk_hw_register_fixed_rate()`, `clk_hw_register_fixed_rate_with_accuracy()`, parent lookups, and OF overlay-based probing.

## Control flow
- The first suite validates direct registration: returned rates and accuracies match stored fixed values.
- The parent suite confirms parent name resolution, verifies child rate ignores parent rate, and verifies fixed accuracy ignores parent accuracy unless explicitly configured otherwise.
- The OF suite applies a DT overlay, registers a temporary platform driver, waits for probe completion, then checks that a consumer sees the configured frequency and accuracy.
- Resource helpers ensure clocks are cleaned up even when assertions fail.

## Dependencies
- KUnit core plus clk-, OF-, platform-device-, and resource-oriented KUnit helpers.
- Test constants from `clk-fixed-rate_test.h`.
- The runtime fixed-rate implementation from `clk-fixed-rate.c`.

## Integration points
- Runs as a KUnit module test suite via `kunit_test_suites(...)`.
- Validates both direct API registration and OF/provider integration paths that real drivers use.

## Risks
- The tests cover representative semantics but not every public registration wrapper or parent-data variant.
- OF overlay tests depend on the companion header-provided overlay payload existing in the test build environment.

## Test/build signals
- This file is itself a primary test signal for the fixed-rate implementation.
- It builds as a GPL KUnit module and defines three suites: basic, OF, and parent behavior.
