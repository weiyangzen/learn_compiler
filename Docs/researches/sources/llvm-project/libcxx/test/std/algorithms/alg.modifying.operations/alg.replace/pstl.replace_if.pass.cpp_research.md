# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.replace/pstl.replace_if.pass.cpp

## Purpose
PSTL execution-policy conformance test for in-place `std::replace_if`, validating predicate replacement under policy overloads.

## Important APIs/Data Structures
`std::replace_if(policy, first, last, pred, new_value)`, execution policies, iterator wrappers, arrays/vectors, and predicate lambdas.

## Control Flow
The test functor runs multiple replacement scenarios through every policy supplied by the test harness and asserts mutated sequences. Cases cover normal mixed predicates, no matches, all matches, empty ranges, and vector storage.

## Dependencies
Uses `<algorithm>`, `<array>`, `<vector>`, assertions, `type_algorithms.h`, `test_execution_policies.h`, and `test_iterators.h`. It is gated for C++17 and complete PSTL support.

## Integration Points
Ensures libc++'s policy overload participates correctly for predicate-based in-place replace, separate from serial and ranges overload sets.

## Risks
Potential regressions include predicate misapplication, wrong mutation count, policy dispatch failures, or iterator category mismatches.

## Test/Build Signals
Runtime assertions under policy/type matrix are the signal; `UNSUPPORTED` lines control build inclusion.
