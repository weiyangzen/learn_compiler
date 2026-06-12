# Research: sources/linux/lib/math/tests/rational_kunit.c

## Purpose
This file defines KUnit tests for `rational_best_approximation`. It validates bounded rational approximation results for known input ratios.

## Important APIs/Data Structures
The local `struct rational_test_param` contains the original numerator and denominator, maximum numerator and denominator, and expected best numerator and denominator. `KUNIT_ARRAY_PARAM` supplies these rows to a parameterized test.

## Control Flow
For each parameter, `rational_test` calls `rational_best_approximation`, then checks both output values with KUnit expectations. The suite is registered through `kunit_test_suite`.

## Dependencies
It depends on KUnit and the rational helper declaration. It is built when `CONFIG_RATIONAL_KUNIT_TEST` is selected.

## Integration Points
The suite name is `rational`. It validates the `rational.o` implementation selected by `CONFIG_RATIONAL`.

## Risks
The suite covers selected approximation cases but not all tie-breaking or overflow-adjacent inputs. It assumes output pointers are valid and denominators are meaningful.

## Test/Build Signals
Passing KUnit execution confirms the helper returns expected bounded numerators and denominators for the covered vectors.
