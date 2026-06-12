# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/is.sorted/pstl.is_sorted.pass.cpp

## Purpose
This PSTL conformance test verifies the execution-policy overload of `std::is_sorted` without an explicit comparator. It checks that policy dispatch preserves ordinary ascending sortedness semantics for empty ranges, short binary patterns, duplicate values, and integer limit values.

## Important APIs/data structures
The central type is `Test<Iter>`, whose call operator is templated on an execution policy and calls `std::is_sorted(policy, first, last)`. It uses libc++ test iterators from `types::forward_iterator_list<int*>`, `TestIteratorWithPolicies`, `test_execution_policies.h`, and `type_algorithms.h` to cover policy and iterator combinations.

## Control flow
`main` instantiates `Test` for every forward iterator type in the test iterator list and every supported execution policy. Each invocation builds local arrays, wraps their bounds in `Iter`, and asserts the boolean result for sorted and unsorted cases. The cases progress from size zero/one through all two-, three-, and four-element 0/1 patterns, then add min/max integer edge cases.

## Dependencies
Depends on `<algorithm>`, `<cassert>`, `<functional>`, `<limits>`, `<numeric>`, and libc++ test support headers for policies, iterators, macros, and type-list iteration. It is disabled before C++17 and when incomplete PSTL support is unavailable.

## Integration points
This file exercises libc++'s PSTL overload set for `is_sorted`, especially the forwarding path from execution-policy algorithms into iterator-based comparisons. It also guards that non-random forward iterators remain accepted by the policy overload.

## Risks
The test assumes execution-policy overloads are semantically equivalent to sequential `is_sorted`; failures can indicate wrong comparator polarity, bad policy SFINAE, or iterator-category assumptions inside PSTL. The exhaustive small-pattern checks are useful but do not stress large parallel partition boundaries.

## Test/build signals
Lit signals are the `UNSUPPORTED` lines for old standards and incomplete PSTL. Runtime success is all `assert` checks passing under every policy/iterator instantiation. There is no `static_assert` because the policy overload is not constexpr.
