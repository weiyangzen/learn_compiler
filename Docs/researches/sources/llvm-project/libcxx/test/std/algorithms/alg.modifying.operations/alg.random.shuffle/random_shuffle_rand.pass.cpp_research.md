# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.random.shuffle/random_shuffle_rand.pass.cpp

## Purpose
Legacy `std::random_shuffle` test for the overload accepting a user random number function object, validating generator invocation and permutation preservation.

## Important APIs/Data Structures
`std::random_shuffle(first,last,gen)`, `RandomGenerator::operator()(std::ptrdiff_t)`, `std::is_permutation`, iterator wrappers, and explicit template argument invocation.

## Control Flow
`test_with_iterator` initializes an array, shuffles it with a `RandomGenerator`, checks it remains a permutation, repeats, then calls the algorithm with explicit template arguments. `main` runs this over random-access and raw pointer iterators.

## Dependencies
Uses `<algorithm>`, `<cstddef>`, `<iterator>`, assertions, `test_macros.h`, and `test_iterators.h`. It is gated to C++03/C++11/C++14 and suppresses deprecation warnings.

## Integration Points
Complements `random_shuffle.pass.cpp` by covering the generator overload of the legacy API.

## Risks
Regressions may ignore the generator, mishandle the generator return range, corrupt elements, or require stronger iterator behavior than random access. Exact order is not asserted because generator behavior is intentionally simple.

## Test/Build Signals
Runtime `is_permutation` assertions verify content preservation. Build flags ensure only supported legacy standards compile the file.
