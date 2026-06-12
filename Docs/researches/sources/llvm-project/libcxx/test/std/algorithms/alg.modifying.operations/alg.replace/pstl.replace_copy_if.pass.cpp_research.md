# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.replace/pstl.replace_copy_if.pass.cpp

## Purpose
PSTL execution-policy test for `std::replace_copy_if`, covering predicate-controlled copy replacement across policy and iterator instantiations.

## Important APIs/Data Structures
`std::replace_copy_if(policy, first, last, result, pred, new_value)`, execution policy helpers, iterator wrappers, arrays/vectors, and predicate lambdas/functors.

## Control Flow
`Test<Iter>` applies policy overloads to sequences with mixed predicate matches, no matches, all matches, empty ranges, and vector-backed data, then asserts output sequences and returned positions. `main` runs the functor across supported policies and iterator categories.

## Dependencies
Uses `<algorithm>`, `<array>`, `<vector>`, assertions, `type_algorithms.h`, `test_execution_policies.h`, and `test_iterators.h`; disabled without C++17/PSTL support.

## Integration Points
Covers the parallel/policy dispatch surface for predicate-based replace-copy in libc++.

## Risks
Regressions could invert predicate semantics, corrupt non-matching copies, return wrong output iterators, or fail under specific execution policy wrappers.

## Test/Build Signals
Runtime assertions for each policy/type combination and build gating through `UNSUPPORTED` lines.
