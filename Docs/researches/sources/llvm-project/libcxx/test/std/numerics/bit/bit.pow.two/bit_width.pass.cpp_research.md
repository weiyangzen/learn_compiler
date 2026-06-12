# Research: sources/llvm-project/libcxx/test/std/numerics/bit/bit.pow.two/bit_width.pass.cpp

## Purpose
This C++20 test validates `std::bit_width`, which returns zero for zero and otherwise one plus the index of the most significant set bit. It also verifies that only unsigned integer types participate.

## Important APIs/Data Structures
The primary API is `std::bit_width(T)`, expected to return `int`. Template `test<T>()` checks return type, noexcept, values around powers of two, maximum values, and selected `__uint128_t` cases. Dummy struct and enum fixtures support overload-resolution rejection checks.

## Control Flow
`main()` performs negative `std::is_invocable_v` checks for signed integers, bool, character types, pointers, user-defined types, and enums. It then runs `test<T>()` in constexpr and runtime forms over standard unsigned types and fixed-width aliases. `_BitInt` sections add guarded 32-, 64-, 128-, and 256-bit cases including high-bit and limb-boundary inputs.

## Dependencies
The file includes `<bit>`, `<cassert>`, `<cstddef>`, `<cstdint>`, `<limits>`, `<type_traits>`, and `test_macros.h`. Extended integer support is conditional on `TEST_HAS_NO_INT128`, `TEST_HAS_EXTENSION(bit_int)`, and `__BITINT_MAXWIDTH__`.

## Integration Points
This test exercises libc++'s `<bit>` public API and its internal highest-set-bit calculation. It is part of the C++20 numerics bit power-of-two suite.

## Risks
The `_BitInt` portions only use byte-aligned widths because `bit_width` depends on digit counts through internal log2 logic. A mismatch between actual bit width and `numeric_limits::digits` would create false failures.

## Test/Build Signals
Passing confirms return type, noexcept, constexpr behavior, unsigned constraints, and correct width computation at ordinary and wide boundaries. Failures generally identify off-by-one errors around powers of two.
