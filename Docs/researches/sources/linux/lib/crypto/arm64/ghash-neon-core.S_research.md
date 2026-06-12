# Research: sources/linux/lib/crypto/arm64/ghash-neon-core.S

## Purpose

This arm64 assembly file implements the ASIMD polynomial multiplication update routine used for GHASH and as a fallback for POLYVAL multiplication.

## Important APIs/Data Structures

The exported entry point is `pmull_ghash_update_p8(size_t blocks, struct polyval_elem *dg, const u8 *src, const struct polyval_elem *h)`. It operates on a 128-bit accumulator, input blocks, and a hash key. The implementation uses vector registers and table/reduction helpers to perform GF(2^128) multiplication without relying solely on direct PMULL paths.

## Control Flow

The function loads the accumulator and key, then iterates over input blocks. For each block it incorporates the source data into the accumulator, performs carryless multiplication/reduction in the GHASH field representation, advances pointers, and stores the final accumulator after all blocks are processed.

## Dependencies

It includes `<linux/linkage.h>` and `<asm/assembler.h>`, and requires ASIMD availability. The C wrapper ensures SIMD context ownership and feature selection.

## Integration Points

`sources/linux/lib/crypto/arm64/gf128hash.h` calls this function from `ghash_blocks_arch()` and from `polyval_mul_arm64()` as an ASIMD fallback when PMULL-specific POLYVAL multiplication is unavailable.

## Risks

Field representation and endian conversion must align with GHASH/POLYVAL callers. Any reduction bug breaks authentication tags. The wrapper must not enter this function without usable SIMD state.

## Test and Build Signals

Signals include GHASH known-answer tests, AES-GCM authentication tests, POLYVAL fallback parity where applicable, multi-block accumulator tests, and successful arm64 assembly on ASIMD-capable configurations.
