# Research: sources/llvm-project/libc/src/__support/frac128.h

## Purpose
Defines `Frac128`, a 128-bit unsigned fractional arithmetic wrapper built on top of libc `UInt<128>`.

## Important APIs/Data Structures
- `Frac128` inherits `UInt<128>` constructors.
- Operators `~`, `+`, `-`, `*`, `+=`, `-=`, and `*=` implement fractional-style arithmetic.
- Multiplication uses `UInt<128>::quick_mul_hi` to keep the high half, matching fixed-fraction semantics.

## Control Flow
- Arithmetic operators convert operands to `UInt<128>`, perform the operation, and construct `Frac128` from result words.
- Compound assignment delegates to the corresponding binary operator.

## Dependencies
- Depends on `big_int.h` and namespace config.
- All behavior is inline/constexpr where supported by `UInt` operations.

## Integration Points
- Useful for decimal/binary conversion or math helpers needing a fixed 128-bit fractional mantissa.
- Interoperates with other big-int support through the inherited `UInt<128>` representation.

## Risks
- Public inheritance exposes all `UInt<128>` operations, not only fractional-safe operations.
- Users must understand multiplication keeps the high half rather than full integer product semantics.

## Test/Build Signals
- Tests should validate carry/borrow behavior and known fractional products.
- Compile tests should confirm constexpr operation with `UInt<128>` constructors.
