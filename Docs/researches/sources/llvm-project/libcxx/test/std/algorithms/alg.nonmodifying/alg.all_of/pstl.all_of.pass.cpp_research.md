# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.all_of/pstl.all_of.pass.cpp

## Purpose
This PSTL test validates execution-policy overloads of `std::all_of`, including SFINAE constraints and behavior across forward iterator wrappers.

## Important APIs/Data Structures
The API is `std::all_of(policy, first, last, pred)`. `EXECUTION_POLICY_SFINAE_TEST(all_of)` creates overload participation checks, while `Test<Iter>` runs policy-specific assertions.

## Control Flow
For every forward iterator wrapper and execution policy, the test checks all-true, failing predicate, empty range, one/two element ranges, no-satisfying-element cases, single-satisfying-element failure, and a 100-element vector.

## Dependencies
It uses `<algorithm>`, `<cassert>`, `<vector>`, and libc++ helpers `test_execution_policies.h`, `test_iterators.h`, `test_macros.h`, and `type_algorithms.h`.

## Integration Points
The file exercises the PSTL policy dispatch layer and verifies that non-policy calls are accepted while invalid policy overload shapes are rejected.

## Risks
It checks results, not real parallelism or predicate invocation counts.

## Test/Build Signals
Unsupported before C++17 and when incomplete PSTL is disabled. Static assertions cover SFINAE; runtime assertions cover behavior.
