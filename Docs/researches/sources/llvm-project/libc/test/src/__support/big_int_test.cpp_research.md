# Research: sources/llvm-project/libc/test/src/__support/big_int_test.cpp

## Purpose
This file is comprehensive unit coverage for libc `BigInt`, `UInt<N>`, and `Int<N>` arithmetic and conversion behavior. It validates signed and unsigned fixed-width integer operations across multiple bit widths and word types.

## Important APIs/Data Structures
Key types include `BigInt<Bits, Signed, Word>`, `UInt<16..1024>`, `Int<128/192>`, integer literal parsing, and mask/count helpers. The typed test list covers native 64/128-bit word variants when available plus smaller custom word configurations such as 16-bit words. Helpers include `parse_bigint`, `mask_trailing_ones`, `mask_leading_ones`, `mask_trailing_zeros`, `mask_leading_zeros`, `ful_mul`, `quick_mul_hi`, `div_uint_half_times_pow_2`, and `pow_n`.

## Control Flow
Typed tests first check modular addition, subtraction, multiplication, division, sign detection, bit masks, and bit counts. Dedicated tests then cover signed add/sub/mul/div with reference constants, bit-casts to floating/native integer types, initialization, multiword add/sub/mul/div/mod/power/shift/bitwise operations, compound assignments, increment overflow, comparisons, full multiplication, high-half multiplication approximations, constexpr arithmetic, fast division remainders, signed comparisons/arithmetic, construction from native `__int128`, alternate word sizes, signed sign extension, and mixed signedness casts.

## Dependencies
It depends on `CPP/optional.h`, `big_int.h`, `integer_literals.h`, libc config/type property macros, math macros, and the unit test framework. Optional test sections depend on native `__int128`, `float128`, and `float16` availability.

## Integration Points
`BigInt` underpins libc floating-point bit manipulation, high-precision decimal conversion, integer literals, and multiword arithmetic used throughout support code. This test is a central signal for correctness of wide integer primitives.

## Risks
The file uses many hand-coded constants; mistakes in expected values can be hard to audit. Arithmetic tests cover many cases but are still deterministic examples rather than randomized fuzzing. Several operations intentionally rely on modular two's-complement wraparound semantics.

## Test/Build Signals
Passing indicates wide integer arithmetic, conversion, casting, masks, shifts, signed extension, and optional native type interoperability remain correct for the tested widths and word types.
