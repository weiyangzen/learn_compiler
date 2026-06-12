# Research: sources/linux/lib/crypto/arm/sha1-armv7-neon.S

## Purpose

This ARMv7 assembly file implements the NEON accelerated SHA-1 block transform exposed as `sha1_transform_neon()`. It processes one or more 64-byte SHA-1 message blocks and updates a `struct sha1_block_state` in place.

## Important APIs/Data Structures

The public entry point is `sha1_transform_neon(struct sha1_block_state *state, const u8 *data, size_t nblocks)`. The file maps the five SHA-1 state words to ARM core registers, uses q-registers for the 80-word message schedule, and defines the four SHA-1 constants `K1` through `K4`. Macros such as `R()`, `_R_F1()` through `_R_F4()`, and `WPRECALC_*()` encode the round functions and NEON schedule generation.

## Control Flow

The function loads the current digest state, prepares round constants, and enters a block loop. For each block it loads the first 16 message words, byte-swaps on little-endian builds, precomputes schedule words with NEON operations, and runs the 80 SHA-1 rounds in four logical phases. After a block, it adds the working variables back into the saved state and repeats until `nblocks` is exhausted.

## Dependencies

It depends on `<linux/linkage.h>` for `ENTRY()`/`ENDPROC()` and `<asm/assembler.h>` for ARM assembler helpers and endian conditionals. It assumes kernel-mode NEON has already been enabled by the C wrapper.

## Integration Points

`sources/linux/lib/crypto/arm/sha1.h` declares this symbol and dispatches to it when `CONFIG_KERNEL_MODE_NEON`, `have_neon`, and `may_use_simd()` permit NEON but SHA-1 Crypto Extensions are unavailable.

## Risks

The implementation is sensitive to register allocation, endian conversion, stack layout, and NEON context ownership. Any schedule macro change can silently corrupt digests across all callers. It must not be entered unless SIMD use is permitted in the current kernel context.

## Test and Build Signals

Build signals include successful ARM assembly with kernel NEON enabled. Runtime signals include SHA-1 known-answer tests passing on ARMv7 NEON systems, agreement with the scalar fallback for multi-block inputs, and no SIMD-state warnings under preemption/softirq stress.
