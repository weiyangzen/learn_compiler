# Research: sources/linux/lib/crypto/arm64/sm3-neon-core.S

## Purpose

This file implements a NEON accelerated arm64 SM3 block transform for CPUs with ASIMD but without SM3 Crypto Extension support.

## Important APIs/Data Structures

The exported entry point is `sm3_neon_transform(struct sm3_block_state *state, const u8 *data, size_t nblocks)`. It defines state word offsets, stack schedule storage, register aliases, vector scratch registers, boolean function macros, round macros `R`, `R1`, `R2`, and message schedule load/update macros.

## Control Flow

The transform allocates stack space for expanded schedule words, loads the digest state and input block, byte-swaps message words, computes SM3 schedule values with NEON vectors, and interleaves schedule generation with scalar round updates. It runs all 64 SM3 rounds, applies feed-forward to the state, stores the updated digest, and repeats for remaining blocks.

## Dependencies

It includes `<linux/linkage.h>` and `<asm/assembler.h>` and requires ASIMD support. The header-level wrapper controls SIMD entry and selects CE over NEON when available.

## Integration Points

`sources/linux/lib/crypto/arm64/sm3.h` calls this routine when `have_neon` is true but `have_ce` is false.

## Risks

The implementation mixes scalar and vector state, making register allocation and stack offsets important. Schedule macro errors or endian mistakes cause digest mismatches. SIMD context rules must be respected.

## Test and Build Signals

Signals include SM3 known-answer vectors on ASIMD-only or forced-NEON paths, multi-block tests, generic parity, and build coverage for the assembly macros.
