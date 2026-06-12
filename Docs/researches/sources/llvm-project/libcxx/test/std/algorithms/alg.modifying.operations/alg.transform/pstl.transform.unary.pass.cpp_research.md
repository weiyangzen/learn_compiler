# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.transform/pstl.transform.unary.pass.cpp

## Purpose
This PSTL test validates execution-policy overloads of unary `std::transform` for forward iterator wrappers, return type preservation, and correctness over multiple input sizes.

## Important APIs/Data Structures
The central API is `std::transform(policy, first, last, result, unary_op)`. `Test<Iter1, Iter2>` is instantiated through `TestIteratorWithPolicies`, covering combinations of input and output forward iterator wrappers.

## Control Flow
For each policy/iterator combination, the test fills a vector with `i + 1`, transforms with `i + 3`, checks the returned output iterator type and position, and verifies every output element equals `i + 4`.

## Dependencies
It uses `<algorithm>`, `<cassert>`, `<vector>`, and libc++ helpers `test_execution_policies.h`, `test_iterators.h`, `test_macros.h`, and `type_algorithms.h`.

## Integration Points
This file belongs to the PSTL algorithm coverage and exercises the execution-policy dispatch surface rather than the sequential overload.

## Risks
The comment notes execution-policy constraint testing conflicts with the unconstrained legacy binary transform overload, so no SFINAE test is performed here.

## Test/Build Signals
The test is unsupported before C++17 and when incomplete PSTL is disabled. Runtime assertions are the primary signal.
