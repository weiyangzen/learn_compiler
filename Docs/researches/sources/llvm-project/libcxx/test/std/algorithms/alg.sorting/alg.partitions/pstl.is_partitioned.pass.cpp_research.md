# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.partitions/pstl.is_partitioned.pass.cpp

## Purpose
This test validates the Parallel STL execution-policy overload of `std::is_partitioned`. It checks forward-iterator compatibility and basic partition predicate outcomes under all libc++ test execution policies.

## Important APIs/Data Structures
- `std::is_partitioned(policy, first, last, pred)`.
- `Test<Iter>` functor invoked for each execution policy.
- libc++ `TestIteratorWithPolicies` and `types::forward_iterator_list<int*>`.
- Test data includes arrays and a larger `std::vector<int>`.

## Control Flow
For each forward iterator type and execution policy, `Test::operator()` checks a simple partitioned range, all-true and all-false predicates, a non-partitioned range, empty and singleton ranges, boundary partition-point cases, and a 150-element vector. `main` dispatches the functor across iterator and policy combinations.

## Dependencies
Includes `<algorithm>`, `<vector>`, libc++ `test_iterators.h`, `test_execution_policies.h`, and `type_algorithms.h`. It is unsupported before C++17 and when the incomplete PSTL is unavailable.

## Integration Points
The file covers libc++ PSTL overload forwarding/dispatch for `is_partitioned`, separate from ranges and serial overload tests.

## Risks
Execution-policy implementations may evaluate predicates differently, but this test uses pure predicates without side effects. A comment labels both first/last partition-point cases similarly, but the data still checks boundary behavior.

## Test/Build Signals
Passing assertions under all supported policies and forward iterator wrappers indicate correct PSTL overload results.
