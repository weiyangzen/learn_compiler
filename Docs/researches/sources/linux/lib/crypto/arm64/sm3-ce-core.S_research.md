# Research: sources/linux/lib/crypto/arm64/sm3-ce-core.S

## Purpose

This arm64 assembly file implements SM3 block compression using ARMv8.2 SM3 Crypto Extension instructions.

## Important APIs/Data Structures

The exported entry point is `sm3_ce_transform(struct sm3_block_state *state, const u8 *data, size_t nblocks)`. It defines `.inst` macros for `sm3partw1`, `sm3partw2`, `sm3ss1`, `sm3tt1a/b`, and `sm3tt2a/b`, plus round macros that use the two SM3 constants in `.Lt`.

## Control Flow

The function loads and reorders the eight-word SM3 state, loads constants, then loops over 64-byte blocks. It byte-swaps input words, executes the first 16 rounds with `a` forms and the remaining rounds with `b` forms while updating the message schedule, xors the result into the previous state, and stores the reordered state at completion.

## Dependencies

It depends on `<linux/linkage.h>`, `<asm/assembler.h>`, and assembler acceptance of the hand-encoded SM3 instructions.

## Integration Points

`sources/linux/lib/crypto/arm64/sm3.h` dispatches to this function when the `SM3` CPU feature is available and SIMD use is allowed.

## Risks

Hand-encoded instruction fields are brittle. State reordering and feed-forward xor semantics must match SM3 exactly. The code must only run on CPUs with SM3 support.

## Test and Build Signals

Signals include SM3 known-answer vectors, multi-block tests, fallback parity with generic/NEON paths, and successful assembly on toolchains that may not name SM3 mnemonics directly.
