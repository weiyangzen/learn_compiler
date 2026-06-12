# Research: sources/linux/lib/crypto/arm/sha1-ce-core.S

## Purpose

This file provides the 32-bit ARM SHA-1 transform that uses ARMv8 Crypto Extension instructions available from AArch32. It is the fastest ARM SHA-1 block path when both NEON and SHA1 hardware support are available.

## Important APIs/Data Structures

The exported entry point is `sha1_ce_transform(struct sha1_block_state *state, const u8 *data, size_t nblocks)`. It uses vector registers for SHA-1 round constants, message words, schedule updates, and the five-word digest state. The main macros are `add_only` and `add_update`, combining SHA-1 hardware rounds with schedule update instructions.

## Control Flow

The transform loads four vectors of round constants and the current state, then iterates over input blocks. Each block loads 64 bytes, conditionally reverses word byte order on little-endian builds, performs the 80 SHA-1 rounds using `sha1c`, `sha1p`, `sha1m`, `sha1h`, `sha1su0`, and `sha1su1`, accumulates the result into the original state, and loops until the block count reaches zero.

## Dependencies

It includes `<linux/linkage.h>` and `<asm/assembler.h>`, requires `.arch armv8-a` plus `.fpu crypto-neon-fp-armv8`, and relies on the caller to have enabled kernel SIMD access.

## Integration Points

`sources/linux/lib/crypto/arm/sha1.h` declares this function and dispatches to it when `elf_hwcap2 & HWCAP2_SHA1` enables the `have_ce` static key.

## Risks

Assembler feature compatibility and CPU feature gating must stay aligned. Incorrect endian handling or state vector packing breaks SHA-1 output. Calling this path without usable SIMD state can corrupt task/kernel floating point state.

## Test and Build Signals

Signals include successful assembly for ARM builds with Crypto Extension support, SHA-1 test vectors passing on CE-capable hardware, fallback parity with `sha1_block_data_order()`, and boot tests that exercise feature detection on CPUs without SHA1 support.
