# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.shift/ranges_shift_right.pass.cpp

## Purpose
This C++23 libc++ conformance test verifies `std::ranges::shift_right` for iterator/sentinel and range overloads, including return subranges, edge shift counts, constexpr evaluation, concept constraints, and move-only style movement behavior.

## Important APIs/Data Structures
The test targets `std::ranges::shift_right(I, S, n)` and `std::ranges::shift_right(R&&, n)`. Local concepts `HasShiftRightIt` and `HasShiftRightR` validate overload participation. `TrackCopyMove` records copy and move assignment/construction counts to check complexity and that shifting uses moves rather than copies.

## Control Flow
`test_iter_sent` runs exhaustive small-size cases for every shift amount from zero through beyond range length, first through iterator/sentinel overloads and then through range overloads. `test()` applies this to all forward iterator wrappers and sentinel variants, then checks the `(last - first) - n` move-bound scenario on vectors of tracked objects.

## Dependencies
It includes `<algorithm>`, `<array>`, `<ranges>`, `<vector>`, plus libc++ test helpers `almost_satisfies_types.h`, `MoveOnly.h`, `test_iterators.h`, `test_macros.h`, and `type_algorithms.h`.

## Integration Points
The file integrates with libc++ ranges algorithm tests and exercises borrowed `subrange` return typing through `std::same_as<std::ranges::subrange<Iter>>`.

## Risks
Coverage depends on helper iterator correctness. It does not inspect unspecified elements outside the returned valid shifted range, so regressions there are intentionally outside scope.

## Test/Build Signals
`UNSUPPORTED` excludes standards before C++23. It raises constexpr step limits when supported and runs both runtime `test()` and `static_assert(test())`.
