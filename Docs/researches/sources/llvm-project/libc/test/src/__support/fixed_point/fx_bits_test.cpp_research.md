# Research: sources/llvm-project/libc/test/src/__support/fixed_point/fx_bits_test.cpp

## Purpose
This file tests `FXBits` and fixed-point bitwise helper operations for all supported short, normal, and long fract/accum variants, signed and unsigned.

## Important APIs/Data Structures
The key templates are `fixed_point::FXBits<T>` and `FXRep<T>`. Tested APIs include `get_sign`, `set_sign`, `get_integral`, `set_integral`, `get_fraction`, `set_fraction`, `get_val`, and bitwise helpers `bit_and`, `bit_or`, and `bit_not`. Integer literal suffixes `_u8`, `_u16`, `_u32`, and `_u64` are used for exact storage assertions.

## Control Flow
Each test creates an `FXBits` wrapper from a raw storage value, verifies empty fields, mutates sign/integral/fraction components, and asserts only the bits available for that fixed-point type are retained. A shared `testBitwiseOps<T>` validates bitwise and/or/not behavior for each type.

## Dependencies
It depends on LLVM libc stdfix macros, `fixed_point/fx_bits.h`, integer literals, and the unit test framework. Build inclusion is gated by the fixed-point CMake file.

## Integration Points
`FXBits` is the bit-level representation helper for libc fixed-point support. The tests anchor fixed-point field widths and bit masks for compiler-supported fixed-point types.

## Risks
Fixed-point syntax and type layout are compiler-dependent, so this file is only meaningful under compilers that implement the expected extension. The tests cover field manipulation and bitwise operations, not arithmetic rounding or saturation.

## Test/Build Signals
Passing confirms sign, integral, fractional masks, raw value reconstruction, and bitwise helper behavior match the expected fixed-point representation.
