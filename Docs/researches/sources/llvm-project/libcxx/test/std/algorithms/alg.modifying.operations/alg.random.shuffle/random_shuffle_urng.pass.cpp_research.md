# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.random.shuffle/random_shuffle_urng.pass.cpp

## Purpose
Modern `std::shuffle` test with a uniform random bit generator, checking lvalue and moved generator usage preserve element permutations.

## Important APIs/Data Structures
`std::shuffle`, `std::minstd_rand`, `std::move`, `std::is_permutation`, and raw pointer ranges.

## Control Flow
`main` initializes an integer array and deterministic generator, shuffles with an lvalue generator, verifies the result is a permutation, then shuffles again with a moved generator and checks permutation preservation again.

## Dependencies
Uses `<algorithm>`, `<random>`, `<utility>`, assertions, and `test_macros.h`. There is no older-standard unsupported gate in this file, but the API is naturally tied to standards that provide `std::shuffle`.

## Integration Points
Provides classic `std::shuffle` coverage alongside legacy `random_shuffle` and C++20 `ranges_shuffle` tests.

## Risks
The file does not verify distribution or exact order, only content preservation and generator acceptance. Bugs in moved-generator handling or range mutation would be caught by permutation checks.

## Test/Build Signals
Runtime assertions via `std::is_permutation` are the test signal.
