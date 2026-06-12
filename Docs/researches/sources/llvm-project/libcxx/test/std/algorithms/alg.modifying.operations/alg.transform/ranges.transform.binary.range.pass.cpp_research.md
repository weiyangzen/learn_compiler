# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.transform/ranges.transform.binary.range.pass.cpp

## Purpose
This test validates the range overload of binary `std::ranges::transform`, with emphasis on borrowed return types, dangling handling for rvalue ranges, projections, and `std::invoke` behavior.

## Important APIs/Data Structures
The API under test is `std::ranges::transform(r1, r2, out, binary_op, proj1, proj2)`. It uses `std::ranges::subrange` to wrap iterator/sentinel pairs and checks `std::ranges::binary_transform_result` aliases.

## Control Flow
`test_iterators` mirrors the iterator-overload cases: full ranges, empty ranges, one-element truncation, and projection/function call counts. `test()` adds dangling return assertions for temporary arrays, projection-return-type checks, and member-pointer projections.

## Dependencies
It includes `<algorithm>`, `<array>`, `<functional>`, `<ranges>`, and libc++ helper headers `test_iterators.h` and `almost_satisfies_types.h`.

## Integration Points
This file pairs with `ranges.transform.binary.iterator.pass.cpp` and focuses on range overload behavior and borrowed iterator propagation.

## Risks
Many constexpr checks are placed inside helper expansion to avoid step-limit problems, but very large input sizes are not tested.

## Test/Build Signals
It is unsupported before C++20. Runtime `test()` and `static_assert(test())` validate both execution modes.
