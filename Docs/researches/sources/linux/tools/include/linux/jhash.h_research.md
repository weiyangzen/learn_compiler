# Research: sources/linux/tools/include/linux/jhash.h

## Purpose
Implements Bob Jenkins lookup3-derived 32-bit hash helpers for byte keys, word arrays, and one-to-three-word inputs.

## Important APIs/data structures
`jhash_size`, `jhash_mask`, `__jhash_mix`, `__jhash_final`, `JHASH_INITVAL`, `jhash`, `jhash2`, `__jhash_nwords`, `jhash_3words`, `jhash_2words`, and `jhash_1word`.

## Control flow
`jhash` accumulates 12-byte blocks into three 32-bit state variables, mixes each full block, handles remaining bytes with fallthrough switch cases, then finalizes. `jhash2` does the same for u32 words. Fixed-word helpers seed and finalize directly.

## Dependencies
Includes `linux/bitops.h` for `rol32` and `linux/unaligned/packed_struct.h` for unaligned 32-bit loads.

## Integration points
Used by hash-table or protocol tooling that needs kernel-compatible Jenkins hash behavior.

## Risks
Hash results depend on endian behavior and are not cryptographic. Fallthrough switch cases are intentional and must not be mechanically broken.

## Test/build signals
Known-vector tests for byte, word, and fixed-word inputs; build with fallthrough warnings enabled.
