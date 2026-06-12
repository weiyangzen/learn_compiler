# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.lex.comparison/lexicographical_compare.pass.cpp

## Purpose
Tests classic `std::lexicographical_compare` with default `<` across many C++17 input iterator categories and character-like element types.

## Important APIs/Data Structures
Uses `std::lexicographical_compare`, templated functors `Test` and `TestIter`, `types::for_each`, and `types::cpp17_input_iterator_list`.

## Control Flow
The test compares prefixes and shifted subranges of `{1,2,3,4}` and `{1,2,3}` with all combinations of first and second iterator categories. `test()` repeats this for `int`, `wchar_t` when available, `char`, and `unsigned char`.

## Dependencies
Depends on `test_macros.h`, `test_iterators.h`, and `type_algorithms.h`.

## Integration Points
Ensures the classic algorithm accepts input iterators and supports optimized or generic paths for character-like types.

## Risks
The cases are small and focus on ordering/length behavior, not complexity or heterogeneous comparison customization.

## Test/Build Signals
Runtime assertions always run; C++20 enables `static_assert(test())`.
