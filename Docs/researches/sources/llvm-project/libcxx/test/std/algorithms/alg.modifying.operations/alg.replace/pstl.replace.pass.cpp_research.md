# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.replace/pstl.replace.pass.cpp

## Purpose
PSTL execution-policy conformance test for `std::replace`, checking policy overload behavior over iterator categories supported by the test matrix.

## Important APIs/Data Structures
`std::replace(policy, first, last, old, new)`, execution policies from `test_execution_policies.h`, iterator wrappers, `types::for_each`, `std::array`, and `std::vector`.

## Control Flow
`Test<Iter>::operator()` runs a collection of arrays/vectors through policy overloads, replacing matching values and asserting final sequences. `main` applies the test across execution policies and iterator types selected by `type_algorithms.h`.

## Dependencies
Uses `<algorithm>`, `<array>`, `<vector>`, assertions, `type_algorithms.h`, `test_execution_policies.h`, and `test_iterators.h`. It is disabled for pre-C++17 and when incomplete PSTL is unavailable.

## Integration Points
Exercises libc++'s parallel algorithm overload layer for replace. It is distinct from classic and ranges replace tests because execution policy dispatch is the integration point.

## Risks
Regressions may ignore the policy overload, replace wrong values, fail empty/no-match cases, or have iterator category assumptions inconsistent with PSTL requirements.

## Test/Build Signals
Runtime assertions under all policy/type instantiations are the behavioral signal. Build `UNSUPPORTED` directives gate standards and PSTL availability.
