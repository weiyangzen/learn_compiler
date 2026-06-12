# Research: sources/linux/lib/math/tests/int_sqrt_kunit.c

## Purpose
This file defines KUnit tests for the integer square-root helper. It validates floor-square-root behavior across small values, perfect squares, non-perfect squares, and large unsigned long cases.

## Important APIs/Data Structures
The local `struct test_case_params` contains an input value, expected result, and description. `params` drives a parameterized KUnit case through `KUNIT_ARRAY_PARAM`.

## Control Flow
For each parameter, `int_sqrt_test` invokes `int_sqrt` and compares the output with `KUNIT_EXPECT_EQ`. KUnit handles suite registration and parameter iteration.

## Dependencies
It depends on `kunit/test.h`, `linux/math.h`, and `linux/limits.h`. It is controlled by `CONFIG_INT_SQRT_KUNIT_TEST`.

## Integration Points
The suite name is `math-int-sqrt`. It validates the exported `int_sqrt` path from the always-built math helper.

## Risks
The test focuses on `int_sqrt`; it does not separately exercise `int_sqrt64`. Boundary coverage is useful but not exhaustive for every word size.

## Test/Build Signals
Passing KUnit output under `math-int-sqrt` confirms floor semantics and selected boundary values.
