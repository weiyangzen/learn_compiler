# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.random.shuffle/random_shuffle.pass.cpp

## Purpose
Legacy `std::random_shuffle` conformance test for C++03 through C++14 modes, ensuring shuffled ranges remain permutations and empty ranges are handled.

## Important APIs/Data Structures
`std::random_shuffle`, `std::is_permutation`, random-access iterator wrappers, raw arrays, `std::array`, and deprecation-warning suppression macros.

## Control Flow
A templated iterator test shuffles an empty array and a fixed array twice, checking each result is a permutation of all elements. `main` also checks raw pointer shuffling against saved original arrays.

## Dependencies
Uses `<algorithm>`, `<array>`, assertions, `test_macros.h`, and `test_iterators.h`. The test requires C++03/C++11/C++14 and disables deprecation warnings.

## Integration Points
Covers the removed/deprecated pre-C++17 random-shuffle API still tested in older standard modes. It is separate from modern `std::shuffle` and ranges shuffle tests.

## Risks
The test intentionally does not require a particular random order. Risks are loss/duplication of elements, crashes on empty ranges, or iterator-category mishandling.

## Test/Build Signals
Runtime permutation assertions are the main signal. Build metadata restricts the test to standards where `random_shuffle` is available.
