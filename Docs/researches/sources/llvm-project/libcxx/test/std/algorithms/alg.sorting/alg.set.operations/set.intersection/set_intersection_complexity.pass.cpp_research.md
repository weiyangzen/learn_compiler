# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.set.operations/set.intersection/set_intersection_complexity.pass.cpp

## Purpose
This C++20 test validates algorithmic complexity signals for both classic `std::set_intersection` and `std::ranges::set_intersection`. It checks comparison counts, projection counts, iterator operations, skip/search optimizations, and standard upper bounds across iterator categories.

## Important APIs/Data Structures
- `std::set_intersection` and `std::ranges::set_intersection`.
- `OperationCounts` tracks comparisons, per-input projection calls, and `IteratorOpCounts`.
- `counted_set_intersection_result<ResultSize>` combines output data with counts.
- `operation_counting_iterator` and `sentinel_wrapper` instrument iterator operations.
- `_LIBCPP_HARDENING_MODE_DEBUG` changes comparison-count expectations through `std_less_comparison_count_multiplier`.

## Control Flow
Helper functions run classic and ranges set intersection with counting comparators/projections and assert result iterators reach the expected ends. Parameterized tests cover worst-case disjoint ranges, identical ranges, low-overlap ranges where logarithmic skipping is expected, and generic upper-bound guarantees for finding single values in ranges of size 1 through 19. `testComplexityBasic` separately verifies the public comparison/projection upper bound. `main` runs all tests, statically asserts the basic and fixed complexity suites, and deliberately avoids static-asserting the exhaustive guarantee suite because it exceeds constexpr step limits.

## Dependencies
Includes `<algorithm>`, `<array>`, `<cstddef>`, `<ranges>`, and libc++ `test_iterators.h`.

## Integration Points
This file protects libc++'s optimized set-intersection implementation and ranges parity with classic algorithm behavior.

## Risks
The test intentionally allows implementations to be "not better than" expected counts, so it protects upper bounds and some optimization shape without requiring exact minimal counts. Debug hardening doubles some `std::less` comparisons, which is handled explicitly.

## Test/Build Signals
Runtime assertions validate operation counts and outputs. Compile-time assertions cover the basic and selected complexity tests while documenting constexpr step-limit exclusions.
