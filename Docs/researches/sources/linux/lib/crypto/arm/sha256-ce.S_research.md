# Research: sources/linux/lib/crypto/arm/sha256-ce.S

## Purpose

This file implements the 32-bit ARM SHA-224/SHA-256 compression transform using ARMv8 SHA2 Crypto Extension instructions in AArch32 mode.

## Important APIs/Data Structures

The public entry point is `sha256_ce_transform(struct sha256_block_state *state, const u8 *data, size_t nblocks)`. It defines a 64-entry `.Lsha256_rcon` constants table and uses vector registers for the eight digest words, four message vectors, and two round-key vectors. Macros `add_only` and `add_update` pair hardware round instructions with message schedule updates.

## Control Flow

The function loads the state, then loops over each 64-byte block. It loads four message vectors, reverses byte order on little-endian builds, initializes the round-constant pointer, and runs 64 rounds with `sha256h`, `sha256h2`, `sha256su0`, and `sha256su1`. After each block it adds the computed state to the saved state and stores the final digest when all blocks are done.

## Dependencies

It depends on `<linux/linkage.h>`, `<asm/assembler.h>`, `.arch armv8-a`, and `.fpu crypto-neon-fp-armv8`. Runtime entry is guarded by the C header’s feature and SIMD checks.

## Integration Points

`sources/linux/lib/crypto/arm/sha256.h` declares this symbol and selects it when the `have_ce` static key is enabled from `HWCAP2_SHA2`.

## Risks

Instruction availability must match the feature gate. Incorrect constants, message byte swapping, or vector lane ordering causes digest mismatches. SIMD context misuse is a kernel correctness risk.

## Test and Build Signals

Build signals include successful ARM assembly on toolchains supporting SHA2 instructions. Runtime signals include SHA-224/SHA-256 known-answer tests passing on SHA2-capable ARM CPUs and fallback parity on systems where `have_ce` is false.
