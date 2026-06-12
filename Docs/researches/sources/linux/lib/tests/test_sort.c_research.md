# Research: sources/linux/lib/tests/test_sort.c

## Purpose
This file provides a simple KUnit regression test for the generic array `sort()` helper.

## Important APIs/Data Structures
The test allocates an integer array of `TEST_LEN` entries and sorts it with `sort(base, num, size, cmpint, NULL)`. `cmpint()` compares two `int` values by subtraction.

## Control Flow
`test_sort()` fills the full array with a deterministic modular sequence, sorts all `TEST_LEN` entries, and asserts adjacent values are nondecreasing. It then refills `TEST_LEN - 1` entries with another deterministic sequence, sorts that shorter range, and checks ordering again.

## Dependencies
The file depends on KUnit, `linux/sort.h`, KUnit/slab allocation, and module metadata.

## Integration Points
It registers suite `lib_sort` through `kunit_test_suites()`. It is a direct smoke test of the generic sort implementation and comparator calling convention.

## Risks
The comparator subtracts integers, which is safe for the generated small values but would be unsafe for arbitrary full-range integers. The test checks ordering but not stability or custom swap functions.

## Test/Build Signals
Passing KUnit execution shows the generic sort can order deterministic integer arrays for both exact and non-power-like element counts.
