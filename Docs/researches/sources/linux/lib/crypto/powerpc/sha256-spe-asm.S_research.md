# Research: sources/linux/lib/crypto/powerpc/sha256-spe-asm.S

## Purpose

`sha256-spe-asm.S` implements a SHA-256 compression function optimized for PowerPC SPE. It uses SPE paired-word operations to handle the message schedule and rounds efficiently.

## Important APIs and Data Structures

- Exported symbol: `ppc_spe_sha256_transform(struct sha256_block_state *state, const u8 *src, u32 blocks)`.
- Registers `rH0` through `rH7` hold the eight SHA-256 state words.
- `rW0` through `rW7` hold paired message schedule words.
- `PPC_SPE_SHA256_K` stores the 64 round constants.
- Macros `R_LOAD_W` and `R_CALC_W` implement initial rounds and schedule expansion.

## Control Flow

The function saves GPR/SPE state, loads the state, then loops over complete 64-byte blocks. It loads the first 16 message words, performs the initial rounds, enters a 16-round schedule loop for the remaining constants, adds the compressed state back into the original state, advances input, and repeats until the block counter reaches zero.

## Dependencies

The file depends on SPE instructions, PowerPC assembler macros, endian-specific loads, and the wrapper in `sha256.h` that enables kernel SPE while preemption is disabled.

## Integration Points

`sha256.h` declares this transform and calls it in bounded batches from `sha256_blocks()`. Generic SHA-256 code supplies padding and public digest APIs.

## Risks

SHA-256 schedule expansion is dense and uses paired 32-bit lanes; register selection or constant-index errors are hard to diagnose. Endian conversion is required for input words. The stack cleanup code intentionally clears saved slots to avoid retaining sensitive SPE state.

## Test and Build Signals

Build signals include `CONFIG_SPE` PowerPC assembly and linkage. Runtime signals include SHA-256 known-answer tests, generic-vs-SPE comparisons over randomized multi-block inputs, and coverage for inputs crossing the wrapper's 1 KiB batching limit.
