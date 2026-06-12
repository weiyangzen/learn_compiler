# Research: sources/linux/lib/crypto/arm64/sha512-ce-core.S

## Purpose

This file implements the arm64 SHA-384/SHA-512 compression transform using FEAT_SHA512 instructions.

## Important APIs/Data Structures

The exported entry point is `sha512_ce_transform(struct sha512_block_state *state, const u8 *data, size_t nblocks)`. It uses `.Lsha512_rcon` for 80 64-bit round constants and a `dround` macro to combine schedule updates with `sha512h`, `sha512h2`, `sha512su0`, and `sha512su1`.

## Control Flow

The transform loads the eight 64-bit state words into vector registers, initializes the round-constant pointer, and loops over 128-byte input blocks. Each block is byte-swapped to big-endian word order, processed through 80 SHA-512 rounds, accumulated into the chaining state, and the loop repeats until all blocks are consumed.

## Dependencies

It includes `<linux/linkage.h>` and `<asm/assembler.h>`. The `.arch armv8-a+sha3` directive is used because assemblers expose SHA-512 instructions under the SHA3 feature name even though the CPU feature gate is SHA512.

## Integration Points

`sources/linux/lib/crypto/arm64/sha512.h` dispatches to this function when `cpu_have_named_feature(SHA512)` enabled the static key and SIMD is usable.

## Risks

Assembler feature naming is a portability risk. Round constants, lane ordering, and byte swapping must be exact for SHA-384/SHA-512 correctness.

## Test and Build Signals

Signals include successful assembly across supported binutils/clang assemblers, SHA-384/SHA-512 known-answer tests on SHA512-capable CPUs, and fallback parity on systems without the feature.
