# Research: sources/linux/include/linux/bitrev.h

## Purpose
`bitrev.h` provides bit-order reversal helpers for 8-, 16-, and 32-bit values, including a byte-wise 32-bit variant. It lets callers use architecture-specific bit-reverse instructions where available while still allowing constant expressions to fold at compile time.

## Important APIs/Data Structures
- Runtime helpers: `__bitrev8()`, `__bitrev16()`, `__bitrev32()`, and `__bitrev8x4()`.
- Constant helpers: `__constant_bitrev8()`, `__constant_bitrev16()`, `__constant_bitrev32()`, `__constant_bitrev8x4()`.
- Public macros: `bitrev8()`, `bitrev16()`, `bitrev32()`, `bitrev8x4()`.
- Fallback data: `byte_rev_table[256]` for byte reversal when no arch-specific implementation is configured.

## Control Flow
If `CONFIG_HAVE_ARCH_BITREVERSE` is enabled, the header aliases the `__bitrev*` helpers to architecture implementations from `<asm/bitrev.h>`. Otherwise, byte reversal uses a lookup table, and wider reversals compose byte or halfword reversals. Public macros test `__builtin_constant_p()` and choose constant mask/shift expressions for compile-time inputs or runtime helpers for variable inputs.

## Dependencies
The header depends on `linux/types.h`, optional `<asm/bitrev.h>`, byte-swap helper `swab32()`, and the out-of-line `byte_rev_table` definition supplied elsewhere in the kernel.

## Integration Points
Consumers are typically protocol, storage, CRC, firmware, or hardware drivers that need reversed bit ordering. It integrates with architecture code through `CONFIG_HAVE_ARCH_BITREVERSE` and with compiler optimization through constant folding.

## Risks
The distinction between full 32-bit reversal and `bitrev8x4()` is important: `bitrev8x4()` reverses bits within each byte lane after byte swapping logic, not an arbitrary endian conversion API. Missing architecture definitions or the fallback table would break links. Callers must use fixed-width integer types to avoid unexpected truncation.

## Test/Build Signals
Builds should cover configurations with and without `CONFIG_HAVE_ARCH_BITREVERSE`. Tests should compare `bitrev8/16/32` against known patterns such as `0x80 -> 0x01` and verify that constant and runtime paths produce identical values.
