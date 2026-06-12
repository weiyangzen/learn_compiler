# Research: sources/llvm-project/libc/src/__support/sign.h

## Purpose
Provides a tiny value type for representing positive and negative signs without exposing raw booleans throughout floating-point and numeric support code.

## Important APIs/Data Structures
`Sign` stores a private `is_negative` flag and exposes `is_pos()`, `is_neg()`, equality operators, `negate()`, and the inline constants `Sign::POS` and `Sign::NEG`.

## Control Flow
All operations are constexpr inline accessors or boolean transformations. Construction is private, so callers use the two static constants or `negate()`.

## Dependencies
Only depends on libc macro attributes for inline declarations.

## Integration Points
Used by floating-point utilities such as `FPBits` and string-to-float parsing to set infinities, NaNs, and parsed numeric signs.

## Risks
The type is intentionally small; behavior risk is low. ABI and ODR correctness depends on the inline variable definitions remaining compatible across translation units.

## Test/Build Signals
Build coverage comes from any target including FP support. Behavioral coverage should check sign propagation through negative numeric parsing, signed zero, infinities, and NaN helpers.
