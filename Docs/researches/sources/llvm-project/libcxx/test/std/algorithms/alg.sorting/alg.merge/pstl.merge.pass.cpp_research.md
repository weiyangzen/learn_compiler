# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.merge/pstl.merge.pass.cpp

## Purpose
Tests Parallel STL overloads of `std::merge` that accept execution policies.

## Important APIs/Data Structures
Uses `std::merge(policy, ...)`, policy iteration helpers, forward iterator lists, fixed arrays, `std::array`, `std::vector`, `std::iota`, and `std::greater`.

## Control Flow
`Test<Iter1, Iter2>` runs policy-parameterized scenarios: basic merge, one empty range, both empty, larger 100+100 merge, and custom predicate merge. `main()` applies the tests over forward iterator combinations and available execution policies.

## Dependencies
Depends on PSTL test helpers and type iteration utilities in addition to standard algorithms and containers.

## Integration Points
Validates that libc++ PSTL merge overloads participate for forward iterators and preserve classic merge results under policy dispatch.

## Risks
Unsupported when incomplete PSTL is unavailable, so coverage is configuration-dependent. The test checks correctness, not actual parallel execution.

## Test/Build Signals
Unsupported before C++17 and under `libcpp-has-no-incomplete-pstl`. Runtime assertions validate policy overload behavior.
