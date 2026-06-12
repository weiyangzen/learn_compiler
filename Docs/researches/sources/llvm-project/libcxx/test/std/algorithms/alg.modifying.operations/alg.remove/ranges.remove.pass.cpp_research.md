# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.remove/ranges.remove.pass.cpp

## Purpose
C++20 ranges conformance test for `std::ranges::remove`, validating constraints, returned subrange, projections, dangling behavior, and in-place compaction semantics.

## Important APIs/Data Structures
`std::ranges::remove`, `std::ranges::subrange`, concept probes `HasRemoveIt`/`HasRemoveR`, `Data<N,M>`, `CompCounter`, projection lambdas, pointer-to-member projections, and iterator wrappers.

## Control Flow
Static assertions verify valid and invalid permutable/range/value combinations. Data-driven helpers remove a chosen value through iterator/sentinel and range overloads and compare the retained prefix. Later tests cover dangling return for temporaries, projection call counts, and pointer-to-member projection support.

## Dependencies
Uses `<algorithm>`, `<array>`, `<ranges>`, assertions, `almost_satisfies_types.h`, and `test_iterators.h`. The file is disabled before C++20.

## Integration Points
Covers the ranges in-place remove algorithm and its `subrange` return convention, pairing with `ranges.remove_if.pass.cpp` and classic remove tests.

## Risks
Regressions may return the wrong new end, require too-strong iterator concepts, ignore projections, over-compare elements, or mishandle temporary ranges. Values after the returned subrange are not specified and are not over-tested.

## Test/Build Signals
Static concept assertions and runtime/constexpr assertions validate behavior; `static_assert(test())` is used under C++20 support.
