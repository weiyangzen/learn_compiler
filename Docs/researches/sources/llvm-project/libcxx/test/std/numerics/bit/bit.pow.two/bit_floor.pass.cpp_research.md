# Research: sources/llvm-project/libcxx/test/std/numerics/bit/bit.pow.two/bit_floor.pass.cpp

## Purpose
This C++20 test validates `std::bit_floor`, which returns zero for zero and otherwise the largest power of two not greater than the input. It also confirms the function is constrained to unsigned integer types.

## Important APIs/Data Structures
The tested API is `std::bit_floor(T)`. `test<T>()` checks exact values around powers of two, maximum-value behavior, return type, and noexcept. `A`, `E1`, and `E2` are negative overload-resolution fixtures.

## Control Flow
`main()` first verifies that a lambda using `std::bit_floor` is not invocable for signed integers, bool, character types, pointers, user types, and enums. It then runs `test<T>()` as `static_assert` and at runtime for standard unsigned types, fixed-width aliases, `std::size_t`, and optionally `__uint128_t`. Guarded `_BitInt` sections exercise 32-, 64-, 128-, and 256-bit values including limb boundaries and all-ones values.

## Dependencies
The file includes `<bit>`, `<cassert>`, `<cstddef>`, `<cstdint>`, `<limits>`, `<type_traits>`, and `test_macros.h`. It depends on libc++ feature macros for `__int128` and `_BitInt`.

## Integration Points
The test belongs to libc++'s C++20 `<bit>` power-of-two coverage. It validates both the public header surface and implementation logic that likely uses bit-width/count-leading-zero primitives.

## Risks
For `_BitInt`, only byte-aligned widths are considered safe because the implementation depends on `numeric_limits::digits` through internal bit-log logic. Incorrect `numeric_limits` support for extended integers can skew expectations.

## Test/Build Signals
Passing demonstrates correct constexpr/runtime results, unsigned-only constraints, and wide-integer handling. Failures near max values or limb boundaries suggest errors in log2 or leading-bit computation.
