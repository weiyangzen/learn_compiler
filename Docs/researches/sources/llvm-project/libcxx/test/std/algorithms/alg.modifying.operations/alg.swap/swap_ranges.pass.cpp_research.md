# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.swap/swap_ranges.pass.cpp

## Purpose
This file tests legacy `std::swap_ranges` across iterator categories, nested arrays, move-only `unique_ptr` payloads, and `vector<bool>` optimized bit iterators.

## Important APIs/Data Structures
The primary API is `std::swap_ranges(first1, last1, first2)`. Test drivers include `TestPtr`, `TestUniquePtr`, `test_simple_cases`, and `test_vector_bool`, covering raw values, `std::array`, nested arrays, `std::unique_ptr<int>`, and bit-packed vectors.

## Control Flow
`test()` runs simple iterator-category pairings, then expands through all forward iterator wrappers for integer arrays. In C++11 and later it tests `unique_ptr` swaps when runtime or C++23 constexpr rules allow. Finally it checks aligned and unaligned `vector<bool>` ranges.

## Dependencies
It includes `<algorithm>`, `<array>`, `<memory>`, `<type_traits>`, `<utility>`, `<vector>`, and libc++ iterator/type helpers.

## Integration Points
The test exercises libc++ swap-range implementation through both normal iterator wrappers and the specialized `vector<bool>::iterator` path.

## Risks
Unequal-length input is not part of this legacy overload's contract and is not tested. `unique_ptr` constexpr coverage depends on standard mode.

## Test/Build Signals
`main` performs runtime checks. `static_assert(test())` is enabled for C++20 and later, with C++23 gating for constexpr `unique_ptr`.
