# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/ranges.max_element.pass.cpp

## Purpose
This test validates `std::ranges::max_element` for iterator/sentinel and range overloads. It checks concept constraints, iterator compatibility, borrowed-range behavior, projections, custom comparators, immobile element support, dangling return behavior, and constexpr execution.

## Important APIs/Data Structures
- `std::ranges::max_element(I, S, Comp, Proj)` and `std::ranges::max_element(R&&, Comp, Proj)`.
- Concept probe `HasMaxElement`.
- Iterator wrappers: `forward_iterator`, `bidirectional_iterator`, `random_access_iterator`, raw pointers, and `sentinel_wrapper`.
- Local `Immobile` type verifies the element algorithm returns iterators without requiring element moves.

## Control Flow
Static assertions validate availability for `std::array<int, 0>` and rejection of non-range/non-orderable inputs. Template helpers exercise empty, singleton, ascending, descending, and duplicate cases across iterator/sentinel and range overloads. Dedicated functions test borrowed ranges through `views::all`, `std::ranges::greater`, projections including pointer projections, immobile arrays, and non-borrowed temporary ranges returning `std::ranges::dangling`. `main` runs the constexpr-capable `test`.

## Dependencies
The file uses `<algorithm>`, `<array>`, `<functional>`, `<ranges>`, and libc++ `test_iterators.h`/`test_macros.h`. The C++20 ranges facility is required.

## Integration Points
It is part of the ranges min/max algorithm test group and verifies libc++'s iterator-returning maximum search implementation.

## Risks
Duplicate maximum behavior is important: the test expects the first maximum. The dangling test depends on `std::array{...}` being a non-borrowed temporary range. Projection count expectations (`2` comparisons, `4` projections for three elements) constrain implementation choices.

## Test/Build Signals
Passing assertions confirm correct returned iterator positions and result types. The final `static_assert(test())` verifies constant-evaluation support for the tested cases.
