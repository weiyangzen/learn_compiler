# Research: sources/gcc/libstdc++-v3/src/c++17/ryu/generic_128.c

## Purpose
Implements the generic 128-bit Ryu conversion for IEEE-compatible floating types up to 128 bits. It converts arbitrary mantissa/exponent/sign triples into shortest decimal form and serializes them, including infinities and NaNs.

## Important APIs/Data Structures
- `floating_decimal_128`: declared in `ryu_generic_128.h`, holds decimal mantissa/exponent/sign.
- `generic_binary_to_decimal(...)`: core generic binary-to-decimal conversion routine.
- `generic_to_chars(...)`: final serializer for decimal or exceptional values.
- `copy_special_str(...)`: handles `NaN` and `Infinity`.
- Debug helper `s(uint128_t)` under `RYU_DEBUG`.

## Control Flow
`generic_binary_to_decimal` first handles zero and exceptional encodings. For finite values it derives the unbiased binary exponent and significand, computes valid decimal bounds, rescales with cached powers from `generic_128.h`, trims trailing digits while preserving round-trip legality, rounds ties to even, and returns a `floating_decimal_128`. `generic_to_chars` either emits the exceptional spellings or prints mantissa digits one at a time, then appends a signed exponent with at least two digits.

## Dependencies
- Uses `uint128_t` arithmetic extensively.
- Depends on `generic_computePow5`, `generic_computeInvPow5`, `mulShift`, `decimalLength`, and divisibility/log helpers from `generic_128.h`.
- Uses the public ABI contract from `ryu_generic_128.h`.

## Integration Points
This is the generic backend for extended floating types where the fixed `float` and `double` Ryu specializations are not sufficient. It also gives libstdc++ a path for working directly from bit representations rather than native floating types.

## Risks
- The algorithm is dense and heavily dependent on exact exponent/mantissa normalization rules.
- Debug printing references bit-level state and would be hard to validate after structural changes.
- Exceptional handling is encoded through the sentinel `FD128_EXCEPTIONAL_EXPONENT`, so callers must preserve that contract.

## Test/Build Signals
- `RYU_DEBUG` adds full internal tracing.
- The file explicitly documents a worst-case output buffer need of 53 characters through the public header contract.
