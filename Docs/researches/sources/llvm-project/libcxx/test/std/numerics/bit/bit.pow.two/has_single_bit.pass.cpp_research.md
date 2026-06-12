# Research: sources/llvm-project/libcxx/test/std/numerics/bit/bit.pow.two/has_single_bit.pass.cpp

## Purpose
This C++20 test validates `std::has_single_bit`, confirming it detects powers of two for unsigned integer inputs and rejects non-unsigned arguments.

## Important APIs/Data Structures
The tested API is `std::has_single_bit(T)`, expected to return `bool`. Template `test<T>()` checks common values, maximum values, high-bit cases, and `__uint128_t` limb-boundary cases. Local `A`, `E1`, and `E2` fixtures support negative invocability checks.

## Control Flow
`main()` first uses a generic lambda and `std::is_invocable_v` to ensure signed integers, bool, character types, pointers, enums, and user types do not match. It then statically and dynamically tests standard unsigned types, fixed-width aliases, and optional `__uint128_t`. `_BitInt` coverage includes both byte-aligned and odd widths because this function does not depend on `numeric_limits::digits` in the same way as some related functions.

## Dependencies
The file includes `<bit>`, `<cassert>`, `<cstddef>`, `<cstdint>`, `<limits>`, `<type_traits>`, and `test_macros.h`. Extension coverage depends on `TEST_HAS_EXTENSION(bit_int)` and `__BITINT_MAXWIDTH__`.

## Integration Points
This file is part of libc++'s `<bit>` power-of-two tests and indirectly supports related algorithms such as `bit_ceil` and `bit_floor`, whose specifications reference single-bit powers.

## Risks
Wide `_BitInt` and odd-width values expose implementation assumptions about multi-limb bit operations. All-ones and two-bit patterns are important because simple high-bit checks can otherwise produce false positives.

## Test/Build Signals
Passing indicates correct constexpr/runtime detection, unsigned-only constraints, and robust handling of ordinary, wide, and odd-width integer representations.
