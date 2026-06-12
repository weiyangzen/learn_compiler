# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.nth.element/nth_element.pass.cpp

## Purpose
This legacy algorithm test verifies `std::nth_element` with the default less-than ordering. It checks partition invariants, permutation preservation, random-access iterator support, move-only element support, and C++20 constexpr execution.

## Important APIs/Data Structures
- `std::nth_element(first, nth, last)`.
- `std::is_permutation` for preserving input multiset.
- `MoveOnly` test type.
- Iterator variants: `random_access_iterator<T*>` and raw pointers.

## Control Flow
The templated `test<T, Iter>` loops through prefixes of a 15-element array and every valid `nth` position, runs `nth_element`, asserts the output is a permutation of the original prefix, verifies all left elements are not greater than the nth value and all right elements are not less, then resets the working array. Additional targeted cases exercise known boundary positions near the front and back of sorted-like inputs. `main` runs the test for `int` and, in C++11+, `MoveOnly`; C++20 adds `static_assert` runs.

## Dependencies
Includes `<algorithm>`, `<cassert>`, libc++ `test_macros.h`, `test_iterators.h`, and `MoveOnly.h`.

## Integration Points
It validates libc++'s non-ranges `nth_element` implementation for standard and wrapped random-access iterators.

## Risks
The exact arrangement around `nth` is unspecified, so the test correctly checks invariants rather than full output ordering. The input reset is essential because `nth_element` mutates the range.

## Test/Build Signals
Runtime assertions validate partition and permutation invariants. C++20 `static_assert` confirms constexpr compatibility for both ordinary and move-only values.
