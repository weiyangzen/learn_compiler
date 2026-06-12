# Research: sources/linux/tools/include/asm-generic/bitops/fls64.h

## Purpose
Provides `fls64()` for finding the one-based most significant bit position in a 64-bit value.

## Important APIs/data structures
`fls64(__u64 x)` with separate implementations selected by `BITS_PER_LONG`.

## Control flow
On 32-bit long platforms it inspects the high 32 bits first, returning `fls(high)+32` when present or `fls(low)` otherwise. On 64-bit long platforms it returns zero for zero input and otherwise `__fls(x)+1`.

## Dependencies
Includes `asm/types.h` and relies on `BITS_PER_LONG`, `fls`, and `__fls` from the bitops include chain.

## Integration points
Used by `linux/log2.h` for 64-bit logarithm helpers and any tool code needing kernel-compatible bit numbering.

## Risks
Compilation fails for unsupported word sizes. The 64-bit path requires `__fls` to be provided elsewhere; include order must supply it.

## Test/build signals
Build on both 32-bit and 64-bit configurations where possible; runtime spot checks should cover zero, low-only bits, high-only bits, and bit 63.
