# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.transform/pstl.transform.binary.pass.cpp

## Purpose
This PSTL test verifies execution-policy overloads of binary `std::transform`, including SFINAE participation and correct results across forward iterator wrappers and all test execution policies.

## Important APIs/Data Structures
The API is `std::transform(policy, first1, last1, first2, result, binary_op)`. `EXECUTION_POLICY_SFINAE_TEST(transform)` generates constraint probes, and `Test<Iter1, Iter2, Iter3>` checks return type and output values.

## Control Flow
For each output iterator and second input iterator, `TestIteratorWithPolicies` runs the first input iterator matrix under the policy suite. Each policy execution covers sizes `0`, `1`, `2`, `100`, and `350`.

## Dependencies
It includes `<algorithm>`, `<cassert>`, `<vector>`, plus libc++ PSTL helpers `test_execution_policies.h`, `test_iterators.h`, `test_macros.h`, and `type_algorithms.h`.

## Integration Points
The file integrates with libc++'s incomplete PSTL test layer and validates that policy overloads require a real execution policy.

## Risks
The test validates observable output, not actual parallel execution behavior or ordering. It is disabled when incomplete PSTL support is unavailable.

## Test/Build Signals
`UNSUPPORTED` skips C++03 through C++14 and `libcpp-has-no-incomplete-pstl`. Static assertions cover SFINAE, while runtime assertions validate results.
