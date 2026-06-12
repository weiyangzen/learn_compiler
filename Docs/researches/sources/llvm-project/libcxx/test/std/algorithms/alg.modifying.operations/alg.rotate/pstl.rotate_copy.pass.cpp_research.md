# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.rotate/pstl.rotate_copy.pass.cpp

## Purpose
PSTL execution-policy conformance test for `std::rotate_copy`, validating policy overload results over iterator and output matrices.

## Important APIs/Data Structures
`std::rotate_copy(policy, first, middle, last, result)`, execution policies, iterator wrappers, `std::array`, `std::vector`, `std::iota`, and type iteration helpers.

## Control Flow
The test functor runs policy rotate-copy on normal, empty, one-element, two-element, and larger vector cases. It asserts output sequences and returned output iterators, then `main` applies the functor over supported policies and iterator types.

## Dependencies
Uses `<algorithm>`, `<array>`, `<numeric>`, `<vector>`, assertions, `test_execution_policies.h`, `test_iterators.h`, `test_macros.h`, and `type_algorithms.h`. Disabled before C++17 and without complete PSTL.

## Integration Points
Covers parallel algorithm dispatch for rotate-copy, complementing serial and ranges rotate-copy tests.

## Risks
Regressions may mishandle boundary middle positions, return wrong output iterator, corrupt output order, or fail policy overload selection.

## Test/Build Signals
Runtime assertions across policy/type instantiations and build gating through `UNSUPPORTED` directives.
