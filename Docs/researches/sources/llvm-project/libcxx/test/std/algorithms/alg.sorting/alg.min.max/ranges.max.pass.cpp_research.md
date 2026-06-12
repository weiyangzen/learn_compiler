# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/ranges.max.pass.cpp

## Purpose
This libc++ C++20 conformance test validates `std::ranges::max` overloads for two arguments, initializer lists, and input ranges. It checks overload participation, return type/reference behavior, comparator and projection handling, tie-breaking, iterator/sentinel coverage, and constexpr execution.

## Important APIs/Data Structures
- `std::ranges::max` with `(const T&, const T&)`, `initializer_list<T>`, and `input_range` overloads.
- Concepts `HasMaxR` and `HasMax2` model SFINAE availability.
- Local test types `NoLessThanOp`, `NotTotallyOrdered`, `Movable`, and `NonTrivialInt` exercise ordering and copyability constraints.
- libc++ helpers: `almost_satisfies_types.h`, `test_iterators.h`, `type_algorithms.h`, and `ASSERT_SAME_TYPE`.

## Control Flow
Static assertions first reject invalid scalar, non-orderable, non-totally-ordered, move-only, and malformed range inputs. `test_2_arguments` checks ordering, reversed comparator semantics, projections, member-pointer invocation, pointer comparison, call counts, and first-argument return on equivalent projected values. `test_initializer_list` and `test_range` repeat projection/comparator/counting/tie cases for list and range overloads, with iterator-category sweeps over input through contiguous iterators and custom sentinels. `main` runs the test and `static_assert(test())`.

## Dependencies
The test depends on `<algorithm>`, `<array>`, `<functional>`, `<ranges>`, and libc++ test iterators and concept-negative helper types. It is unsupported before C++20.

## Integration Points
This file belongs to the libc++ algorithm conformance suite and integrates with the lit test runner as a normal `.pass.cpp` file. It guards the implementation of `ranges::max` and the standard ranges customization constraints.

## Risks
The test assumes `ranges::max` is not called on empty ranges or initializer lists. Comparator/projection count assertions are sensitive to implementation strategy but intentionally encode standard complexity requirements. Tie-breaking asserts the first maximum is returned, which catches subtle changes in comparison polarity.

## Test/Build Signals
Successful runtime assertions and `static_assert(test())` indicate both runtime and constant-evaluation support. Constraint failures are compile-time signals via `static_assert(!HasMaxR<...>)`.
