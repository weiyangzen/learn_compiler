# Research: sources/linux/lib/math/tests/int_log_kunit.c

## Purpose
This file defines KUnit tests for fixed-point `intlog2` and `intlog10`. It checks expected scaled values for zero, powers, selected non-powers, and maximum 32-bit input.

## Important APIs/Data Structures
The local `struct test_case_params` stores input value, expected result, and display name. Separate arrays cover base-2 and base-10 cases. KUnit parameter generators are created for each array.

## Control Flow
KUnit invokes `intlog2_test` and `intlog10_test` once per parameter. Each test calls the corresponding logarithm helper and checks equality with `KUNIT_EXPECT_EQ`.

## Dependencies
It depends on `kunit/test.h` and `linux/int_log.h`. It is included by the tests Makefile under `CONFIG_INT_LOG_KUNIT_TEST`.

## Integration Points
The suite name is `math-int-log`. It validates the exported helpers from `int_log.c` and documents the current approximation outputs.

## Risks
The expected values encode approximation details, not exact mathematical logs. Any intentional algorithm or table change requires synchronized test updates. The zero cases exercise the current warning-and-zero behavior but do not assert warning emission.

## Test/Build Signals
Passing KUnit output under `math-int-log` indicates the fixed-point scale and approximation behavior stayed stable for the covered cases.
