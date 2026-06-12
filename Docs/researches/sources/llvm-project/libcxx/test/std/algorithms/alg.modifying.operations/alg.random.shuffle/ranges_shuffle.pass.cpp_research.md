# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.random.shuffle/ranges_shuffle.pass.cpp

## Purpose
C++20 ranges conformance test for `std::ranges::shuffle`, covering iterator/sentinel and range overloads, random-access/permutable constraints, generator constraints, and return type.

## Important APIs/Data Structures
`std::ranges::shuffle`, `RandGen`, `BadGen`, `std::uniform_random_bit_generator`, concept probes, `std::ranges::sort`, `std::ranges::subrange`, and iterator/sentinel wrappers.

## Control Flow
Static assertions reject invalid random-access iterators, bad sentinels, non-permutable iterators, and non-URBG generators. `test_one` shuffles through both overload forms, asserts the returned iterator equals end, then sorts original and shuffled arrays to confirm permutation equality. Generator tests exercise const/non-const call operators, temporaries, lvalues, and moved generator instances.

## Dependencies
Uses `<algorithm>`, `<array>`, `<concepts>`, `<random>`, `<ranges>`, `<utility>`, `almost_satisfies_types.h`, `test_iterators.h`, and `test_macros.h`. It is C++20-only.

## Integration Points
Validates libc++'s ranges shuffle overload set and generator concepts, complementing classic `std::shuffle` tests.

## Risks
Distribution quality is not tested, only API constraints and permutation preservation. Risks include accepting non-random-access inputs, returning the wrong end iterator, failing moved generators, or corrupting elements.

## Test/Build Signals
Constraint `static_assert`s and runtime sorted-permutation assertions are the primary signals. Pre-C++20 modes are unsupported.
