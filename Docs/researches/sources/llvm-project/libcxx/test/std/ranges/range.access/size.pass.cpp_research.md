# Research: sources/llvm-project/libcxx/test/std/ranges/range.access/size.pass.cpp

## Purpose
Conformance coverage for `std::ranges::size` over arrays, member `size`, ADL `size`, disabled sized ranges, invalid return types, and sized sentinel fallback.

## Important APIs/Data Structures
`RangeSizeT = decltype(std::ranges::size)`, `std::ranges::size`, `std::ranges::disable_sized_range`, member and ADL `size`, array extent handling, and `sentinel - iterator` sizing.

Local scaffolding observed in this file includes: static_assert checks, testArrayType, testHasSizeMember, testHasSizeFunction, testRanges. Header dependencies include <ranges>, <cassert>, <utility>, "test_macros.h", "test_iterators.h".

## Control Flow
Runs compile-time invocability checks first, then constexpr helper functions for arrays, member-size preference over ADL, ADL-only size, invalid returns, disabled sized ranges, and begin/end sized-sentinel fallback. `main` executes the constexpr test set and repeats it as `static_assert`. `main` runs constexpr-capable helper tests and repeats them in `static_assert` where present.

## Dependencies
Depends on libc++ test support headers such as `test_macros.h` and `test_iterators.h` where needed, plus standard `<ranges>`, type traits, assertions, and utility headers. It intentionally models only the public CPO behavior visible from this test file.

## Integration Points
Feeds the standard ranges access layer used by containers, views, and algorithms that query range cardinality generically.

## Risks
The tricky paths are uncvref handling for `disable_sized_range`, rejection of merely convertible or bool sizes, preference of member `size`, P2602R2 poison-pill interactions, and signed/unsigned result preservation.

## Test/Build Signals
Normal `.pass.cpp` with runtime `assert`s and constexpr `static_assert`; UNSUPPORTED: c++03, c++11, c++14, c++17
