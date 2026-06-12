# Research: sources/linux/tools/include/linux/bitfield.h

## Purpose
Provides checked bitfield extraction, preparation, replacement, and endian-aware encoded field helpers.

## Important APIs/data structures
`FIELD_MAX`, `FIELD_FIT`, `FIELD_PREP`, `FIELD_GET`, `field_multiplier`, `field_mask`, `field_max`, and generated helpers like `u32_encode_bits`, `u32_replace_bits`, `le32_get_bits`, and big-endian equivalents.

## Control flow
Compile-time field macros validate constant nonzero contiguous masks, value fit, and register type width before shifting/masking. Runtime helper generation computes the field's low-bit multiplier, derives an unshifted mask, and applies endian conversion wrappers for typed helpers.

## Dependencies
Includes `linux/build_bug.h`, `linux/kernel.h`, and `asm/byteorder.h`; uses compiler error attributes and endian conversion macros.

## Integration points
Used by register and protocol helpers that need kernel-compatible bitfield manipulation in tools builds.

## Risks
Invalid masks intentionally fail at compile time when detectable. Runtime helpers call compile-time error stubs only when the compiler can prove bad constant inputs.

## Test/build signals
Compile tests should include valid masks, non-contiguous masks, too-large constants, and endian helper round trips.
