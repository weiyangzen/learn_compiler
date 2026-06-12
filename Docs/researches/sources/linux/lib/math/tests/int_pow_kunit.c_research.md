# Research: sources/linux/lib/math/tests/int_pow_kunit.c

## Purpose
This file defines KUnit tests for `int_pow`, the unsigned integer exponentiation helper.

## Important APIs/Data Structures
The local `struct test_case_params` stores base, exponent, expected result, and a descriptive name. `KUNIT_ARRAY_PARAM` creates the parameter source, and a single parameterized KUnit case executes all rows.

## Control Flow
KUnit calls `int_pow_test` for each parameter. The test computes `int_pow(tc->base, tc->exp)` and compares it against the expected result with `KUNIT_EXPECT_EQ`.

## Dependencies
It depends on KUnit and the header that declares `int_pow`. It is built through `math/tests/Makefile` when `CONFIG_INT_POW_KUNIT_TEST` is selected.

## Integration Points
The suite name is `math-int-pow`. It validates the always-built `int_pow.o` helper used by kernel callers.

## Risks
The suite covers common cases but does not deeply exercise overflow wraparound. If callers rely on overflow behavior, additional tests would be needed.

## Test/Build Signals
Successful KUnit execution confirms the public signature and basic exponentiation-by-squaring behavior remain intact.
