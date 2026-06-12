# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.find/pstl.find_if_not.pass.cpp

## Purpose
This test verifies PSTL `std::find_if_not` execution-policy overloads.

## Important APIs/Data Structures
It uses `EXECUTION_POLICY_SFINAE_TEST(find_if_not)`, forward iterator type lists, `TestIteratorWithPolicies`, vectors, and negated lambda predicates.

## Control Flow
The test runs middle, no-match, first, empty, one-element, two-element, and large-vector late-match searches for every supported policy and iterator wrapper.

## Dependencies
It includes `<algorithm>`, `<cassert>`, `<vector>`, `test_macros.h`, `test_execution_policies.h`, `test_iterators.h`, and `type_algorithms.h`.

## Integration Points
It participates in libc++ PSTL tests and ensures the execution-policy overload is constrained to execution policies.

## Risks
Risks include confusing `find_if` with `find_if_not`, incorrect result unwrapping through `base`, and policy-overload SFINAE regressions.

## Test/Build Signals
The file is unsupported before C++17 and without incomplete PSTL support. SFINAE static assertions and runtime assertions are the core success signals.
