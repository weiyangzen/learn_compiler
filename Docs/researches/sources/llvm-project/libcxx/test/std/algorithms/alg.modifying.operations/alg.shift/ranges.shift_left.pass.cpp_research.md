# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.shift/ranges.shift_left.pass.cpp

## Purpose
C++23 ranges conformance test for `std::ranges::shift_left`, covering constraints, custom difference types, returned subranges, move semantics, range overloads, and edge shifts.

## Important APIs/Data Structures
`std::ranges::shift_left`, concept probes `HasShiftLeftIt`/`HasShiftLeftR`, custom `DiffTypeIter` and `incrementable_traits`, `TrackCopyMove`, `MoveOnly`, iterator/sentinel wrappers, `std::ranges::copy`, and `std::ranges::equal`.

## Control Flow
Static concept checks validate iterator/sentinel/range and difference-type requirements. `test_iter_sent` runs shifts by ordinary `k`, zero, exactly size, greater than size, and negative-like/custom cases through iterator/sentinel and range overloads, checking returned `subrange` and resulting prefix. Additional tests verify move-only support and copy/move tracking.

## Dependencies
Uses `<algorithm>`, `<array>`, `<iterator>`, `<ranges>`, `<vector>`, `almost_satisfies_types.h`, `MoveOnly.h`, `test_iterators.h`, and `type_algorithms.h`. It is disabled before C++23 and adds constexpr step budget flags.

## Integration Points
Covers the C++23 ranges shift-left algorithm in libc++ and its interaction with iterator traits and move semantics.

## Risks
Regressions may mishandle `n <= 0`, `n >= size`, custom difference conversions, move-only elements, returned subrange boundaries, or sentinel variants. Large constexpr step requirements are already acknowledged by compile flags.

## Test/Build Signals
Compile-time concept assertions, runtime/constexpr assertions, and `static_assert(test())` validate behavior under the C++23 gate.
