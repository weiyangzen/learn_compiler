# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/ranges.minmax.pass.cpp

## Purpose
This test covers `std::ranges::minmax` value, initializer-list, and range overloads. It verifies result aliases, constraints, min/max result values, comparator/projection invocation, tie semantics, move-iterator safety, and constexpr behavior.

## Important APIs/Data Structures
- `std::ranges::minmax` returning `ranges::minmax_result<const T&>`, `ranges::minmax_result<T>`, or range value results.
- Alias check for `std::ranges::minmax_result<T>` and `std::ranges::min_max_result<T>`.
- Local invalid types `NoLessThanOp`, `NotTotallyOrdered`, and `MoveOnly`.
- Iterator/sentinel wrappers and `std::move_iterator` range cases.

## Control Flow
Static assertions establish overload availability and result types. `test_2_arguments` validates ordered/reversed inputs, comparator and projection inversion, member-pointer projection, member-function comparator, and reference identity when no swap is needed. `test_initializer_list` validates projection, comparator, comparison/projection counts, `std::invoke`, single-element, ascending, and descending cases. `test_range` runs iterator-category sweeps and adds leftmost-min/rightmost-max tie checks, rvalue arrays, and move-iterator ranges to ensure input and forward iterators are not moved from multiple times.

## Dependencies
Uses `<algorithm>`, `<array>`, `<functional>`, `<memory>`, `<ranges>`, `<string>`, and libc++ `test_iterators.h`.

## Integration Points
This file targets libc++'s ranges aggregate min/max algorithm and result-object ABI/API behavior.

## Risks
Tie semantics are asymmetric: minimum is leftmost and maximum is rightmost. The move-iterator cases protect against algorithms that reread moved-from elements. Complexity count assertions force the pairwise comparison strategy for small ranges.

## Test/Build Signals
Runtime and compile-time assertions validate values, result types, and constexpr support. Constraint static assertions flag incorrect participation for invalid range/value types.
