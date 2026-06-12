# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/alg.sorting/pstl.is_partitioned.pass.cpp

## Purpose
This PSTL test verifies that `std::is_partitioned` with an execution policy calls its predicate exactly `N` times for a range of length `N`.

## Important APIs/Data Structures
The test uses `<algorithm>` and execution-policy overloads. It tracks predicate invocations with a counter captured by the predicate object or lambda and checks the count after calling `std::is_partitioned`.

## Control Flow
`main` prepares a small input range, invokes the policy-based `is_partitioned`, and asserts that the predicate call count equals the number of elements. The actual partition result is secondary to the call-count contract being tested.

## Dependencies
Lit excludes C++03, C++11, C++14, and configurations where libc++'s incomplete PSTL is disabled.

## Integration Points
The test covers libc++ PSTL algorithm dispatch for `is_partitioned`, including the bridge from policy overload to the sequential or backend implementation.

## Risks
Parallel implementations can be tempted to short-circuit or over-evaluate predicates. Either behavior would break this test's expectation for exact call count.

## Test/Build Signals
Passing means the policy overload is available and evaluates the predicate exactly once per element for the tested scenario.
