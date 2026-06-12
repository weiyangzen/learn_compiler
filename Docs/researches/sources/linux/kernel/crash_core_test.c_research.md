# Research: sources/linux/kernel/crash_core_test.c

## Purpose
This file is a KUnit suite for `crash_exclude_mem_range()` from `crash_core.c`. It exercises memory-range exclusion behavior for no-overlap, edge-overlap, full deletion, interior split, point exclusions, and regression cases.

## Important APIs and Data Structures
- `create_crash_mem()` allocates a test `struct crash_mem` with configurable `max_nr_ranges`, initial range count, and initial ranges.
- `assert_ranges_equal()` compares actual and expected `struct range` arrays.
- `struct exclude_test_param` describes one parameterized test case.
- `run_exclude_test_case()` invokes `crash_exclude_mem_range()` and validates the return value plus resulting ranges.
- `crash_exclude_mem_range_test_cases` and `crash_exclude_mem_range_suite` register the KUnit suite.

## Control Flow
Each parameterized case builds a `crash_mem`, calls `crash_exclude_mem_range(mem, exclude_start, exclude_end)`, and asserts the result. On success, it compares the whole resulting range list. On expected errors, it checks that `nr_ranges` remains at the initial value, which is especially important for split failures caused by insufficient capacity.

The first test group exhausts relative positions of one excluded range against one existing range. The second group captures regressions: excluding the low 1 MiB across adjacent ranges and an out-of-bound/split-capacity case that should return `-ENOMEM`.

## Dependencies
The test depends on KUnit, `linux/crash_core.h`, `struct crash_mem`, `struct range`, and the exported `crash_exclude_mem_range()` implementation. It uses KUnit allocation and assertion helpers.

## Integration Points
This suite is compiled and run as kernel KUnit coverage for crash dump memory-map manipulation. Its cases document the expected contract for callers that prepare crash memory lists before building vmcore headers.

## Risks
The tests assume input ranges are sorted in ascending order, matching the production helper contract. Error-path content checking is limited mostly to `nr_ranges`, so partial mutations of range boundaries before `-ENOMEM` would not always be caught. Several comments use C++-style `//`, which is accepted by the kernel compiler but differs from common kernel comment style.

## Test and Build Signals
The file itself is the test signal. Build/run requires KUnit and the crash core helper to be available in the test configuration. A useful invocation would run the `crash_exclude_mem_range_tests` KUnit suite and verify both `exclude_single_range_test` and `exclude_range_regression_test` pass.
