# Research: sources/linux/lib/crypto/powerpc/sha1-spe-asm.S

## Purpose

`sha1-spe-asm.S` implements a SHA-1 compression function optimized for the PowerPC SPE SIMD instruction set. It processes multiple blocks while using paired 32-bit operations in SPE registers.

## Important APIs and Data Structures

- Exported symbol: `ppc_spe_sha1_transform(struct sha1_block_state *state, const u8 *data, u32 nblocks)`.
- SPE registers hold paired message schedule words and temporaries through `ev*` instructions.
- `PPC_SPE_SHA1_K` stores the four SHA-1 phase constants.
- Macros `R_00_15`, `R_16_19`, `R_20_39`, `R_40_59`, and `R_60_79` encode round groups and message expansion.

## Control Flow

The function creates a stack frame, saves nonvolatile GPR/SPE state, loads the SHA-1 state and constant table, and enters a CTR-controlled block loop. It loads the initial 16 message words, expands later words with SPE vector operations, executes the 80 rounds, adds the old state back, stores the result, advances the input pointer, and repeats for `nblocks`.

## Dependencies

The file depends on SPE assembler support, PowerPC ABI macros, endian configuration, and the wrapper in `sha1.h` that enables kernel SPE while preemption is disabled.

## Integration Points

`sha1.h` uses this transform when `CONFIG_SPE` is enabled. The wrapper batches blocks into bounded units to keep the preemption-disabled SPE window short.

## Risks

The code saves and later clears parts of the stack frame because SPE registers may contain sensitive data from other contexts. Endian-specific pointer advancement differs between big- and little-endian paths. SPE availability and preemption gating must be correct to avoid corrupting user or kernel SPE state.

## Test and Build Signals

Build signals include successful compilation with `CONFIG_SPE`. Runtime signals include SHA-1 known-answer tests, multi-block tests crossing the wrapper's `MAX_BYTES` boundary, and SPE state/preemption debug validation.
