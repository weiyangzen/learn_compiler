# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/is.sorted/pstl.is_sorted_comp.pass.cpp

## Purpose
This PSTL test verifies `std::is_sorted` with an execution policy and an explicit comparator. It focuses on descending order through `std::greater<int>` and mirrors the non-comparator test's coverage of small patterns and integer extremes.

## Important APIs/data structures
The file defines `Test<Iter>` with a policy-parameterized call operator. The important API is `std::is_sorted(policy, first, last, std::greater<int>())`, run through `TestIteratorWithPolicies` over libc++ forward iterator wrappers.

## Control flow
`main` drives all policy and iterator combinations. For each combination, local arrays are checked as descending-sorted or not, including empty/singleton ranges, all 0/1 patterns up to length four, and signed integer min/max arrangements. The final cases verify longer strictly descending and deliberately broken descending sequences.

## Dependencies
Depends on `<algorithm>`, `<cassert>`, `<functional>`, `<limits>`, `<numeric>`, and libc++ policy/iterator/type-list test headers. It is skipped for C++03 through C++14 and for configurations without incomplete PSTL support.

## Integration points
The test integrates with the PSTL conformance matrix by validating comparator forwarding for execution-policy algorithms. It complements the ascending `pstl.is_sorted.pass.cpp` test and helps catch accidental use of `operator<` when a comparator was supplied.

## Risks
Comparator polarity is the main risk: an implementation that ignores or reverses `std::greater` will fail many cases. The test still uses only small arrays, so it does not prove chunked or vectorized parallel comparator aggregation is correct for large data.

## Test/build signals
Build gating comes from the PSTL and standard-version `UNSUPPORTED` annotations. Runtime pass requires all assertions under every execution policy and forward iterator instantiation to hold.
