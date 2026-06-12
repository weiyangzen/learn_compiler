# Research: sources/linux/lib/crypto/arm64/sha1-ce-core.S

## Purpose

This file implements the arm64 SHA-1 block transform using ARMv8 SHA1 Crypto Extension instructions.

## Important APIs/Data Structures

The exported entry point is `sha1_ce_transform(struct sha1_block_state *state, const u8 *data, size_t nblocks)`. It uses vector registers for the four SHA-1 round constants, the message schedule, and digest state. Macros `loadrc`, `add_only`, and `add_update` encode constants, round execution, and schedule updates.

## Control Flow

The function loads round constants and state, then loops over 64-byte blocks. Each block is loaded into four vectors, byte-swapped into SHA-1 word order, processed through all 80 rounds using `sha1c`, `sha1p`, `sha1m`, `sha1h`, `sha1su0`, and `sha1su1`, then accumulated into the chaining state. The updated state is stored after the final block.

## Dependencies

It depends on `<linux/linkage.h>`, `<asm/assembler.h>`, and `.arch armv8-a+crypto`. The caller must have checked `SHA1` CPU feature support and SIMD usability.

## Integration Points

`sources/linux/lib/crypto/arm64/sha1.h` declares and dispatches to this function when `have_ce` is enabled; otherwise it uses the generic SHA-1 blocks function.

## Risks

State packing between four-vector and scalar digest layout is fragile. Feature detection must match instruction usage. SIMD entry outside `scoped_ksimd()` would violate kernel vector rules.

## Test and Build Signals

Signals include arm64 assembly success, SHA-1 known-answer vectors on SHA1-capable CPUs, long-message tests, and generic fallback parity when the feature is disabled.
