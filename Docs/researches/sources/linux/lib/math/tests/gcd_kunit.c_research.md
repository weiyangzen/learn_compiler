# Research: sources/linux/lib/math/tests/gcd_kunit.c

## Purpose
This file defines a KUnit test suite for the `gcd` helper. It verifies ordinary, zero, identical, coprime, and maximum-value inputs.

## Important APIs/Data Structures
The local `struct test_case_params` stores two input values, the expected result, and a case name. `params` is exposed as a parameter generator through `KUNIT_ARRAY_PARAM`. The suite uses `KUNIT_CASE_PARAM` and `kunit_test_suite`.

## Control Flow
For each generated parameter, `gcd_test` reads `test->param_value`, calls `gcd`, and compares the result with `KUNIT_EXPECT_EQ`. KUnit handles iteration over the parameter array and suite registration.

## Dependencies
It depends on `kunit/test.h`, `linux/gcd.h`, and `linux/limits.h`. It is built when `CONFIG_GCD_KUNIT_TEST` is enabled.

## Integration Points
The suite name is `math-gcd`, and the tests are wired by `math/tests/Makefile`. It directly validates the always-built `gcd.o` implementation.

## Risks
The cases are representative but not exhaustive. Performance path differences controlled by `efficient_ffs_key` are not explicitly toggled here.

## Test/Build Signals
Successful KUnit execution reports all parameterized cases passing under `math-gcd`. Build success confirms the public `gcd` header/API remains compatible.
