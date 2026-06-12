# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.swap/ranges.swap_ranges.pass.cpp

## Purpose
This C++20 ranges test verifies `std::ranges::swap_ranges` for iterator/sentinel and range overloads, mixed range lengths, borrowed/rvalue range return typing, proxy iterators, and `vector<bool>` optimized paths.

## Important APIs/Data Structures
The target APIs are `std::ranges::swap_ranges(first1,last1,first2,last2)` and `std::ranges::swap_ranges(r1,r2)`, returning `std::ranges::swap_ranges_result` / `in_in_result`. Helper templates iterate over `types::cpp20_input_iterator_list`, `ProxyIterator`, sentinels, arrays, vectors, and `std::vector<bool>`.

## Control Flow
`test_iterators` validates basic and 100-element swaps for every iterator pair. `test()` adds direct range cases, unequal-length cases that stop at the shorter range, borrowed view cases, rvalue dangling return checks, proxy iterator cases, and aligned/unaligned `vector<bool>` bit swaps.

## Dependencies
It uses `<algorithm>`, `<array>`, `<ranges>`, `<vector>`, and helper headers `test_iterators.h` and `type_algorithms.h`.

## Integration Points
The test is tied to libc++ ranges algorithm return-type conventions and `vector<bool>` specialization behavior.

## Risks
The file includes `<cstdio>` but does not use it. The `vector<bool>` optimization is tested functionally, not by inspecting implementation dispatch.

## Test/Build Signals
Standards before C++20 are unsupported. `main` runs `test()` and `static_assert(test())`, so failures surface both at runtime and during constant evaluation.
