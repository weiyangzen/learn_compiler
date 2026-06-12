# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.nth.element/ranges_nth_element.pass.cpp

## Purpose
This C++20 test verifies `std::ranges::nth_element` iterator/sentinel and range overloads. It covers concepts and constraints, partition correctness, return iterator type/value, custom comparators, projections, `std::invoke`, dangling returns, sentinel combinations, and constexpr behavior.

## Important APIs/Data Structures
- `std::ranges::nth_element(I, I, S, Comp, Proj)` and `std::ranges::nth_element(R&&, iterator_t<R>, Comp, Proj)`.
- Concepts `HasNthElementIt` and `HasNthElementR`.
- Helper `verify_nth` checks partition invariants and equivalence to fully sorted nth value.
- `std::optional<int>` represents absent expected value when `nth == end`.

## Control Flow
Static assertions reject bad random-access iterators, bad sentinels, non-copyable comparators, const/non-sortable iterators, and invalid ranges. Test helpers run both overload forms for empty, small, duplicate-heavy, sorted, descending, and repeating arrays across random-access, contiguous, raw pointer, and sentinel-wrapped combinations. Additional cases validate `ranges::greater`, member projections, member-function comparator/projection via `std::invoke`, and `std::ranges::dangling` for non-borrowed temporaries. `main` executes `test` and `static_assert(test())`.

## Dependencies
Includes `<algorithm>`, `<array>`, `<concepts>`, `<functional>`, `<iterator>`, `<optional>`, `<ranges>`, and libc++ `almost_satisfies_types.h`/`test_iterators.h`.

## Integration Points
This file guards libc++'s C++20 ranges nth-element implementation, result convention, and sortable constraints.

## Risks
The algorithm mutates inputs and has unspecified ordering except partition invariants. `nth == end` must leave the input unchanged in these test cases. Borrowed-range/dangling behavior is easy to regress when return-type plumbing changes.

## Test/Build Signals
Compile-time concept assertions indicate constraint correctness. Runtime and constexpr assertions validate returned end iterator, partition properties, and projection/comparator behavior.
