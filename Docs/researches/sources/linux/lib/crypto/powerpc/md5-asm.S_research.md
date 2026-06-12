# Research: sources/linux/lib/crypto/powerpc/md5-asm.S

## Purpose

`md5-asm.S` implements the MD5 compression function for PowerPC. It accelerates block processing by unrolling all 64 MD5 rounds in integer assembly.

## Important APIs and Data Structures

- Exported symbol: `ppc_md5_transform(u32 *state, const u8 *data, size_t nblocks)`.
- Registers `rH0` through `rH3` hold the four MD5 state words.
- Registers `rW00` through `rW15` hold the 16 message words.
- Macros `R_00_15`, `R_16_31`, `R_32_47`, and `R_48_63` encode the four MD5 Boolean functions, constants, rotations, and message schedule order.

## Control Flow

The function saves nonvolatile registers, loads the current digest state, and uses `mtctr` for the number of blocks. For each 64-byte block, it loads message words with endian handling, executes four groups of 16 rounds, adds the compressed state back into memory, advances the input pointer, and loops until all blocks are processed.

## Dependencies

The file depends on PowerPC assembler support headers for ABI macros, endian defines, and stack frame layout. It is declared by `md5.h`, which passes the generic MD5 block state into this transform.

## Integration Points

`sources/linux/lib/crypto/powerpc/md5.h` wraps this symbol in `md5_blocks()`. The generic MD5 library owns padding/finalization and delegates complete block compression to this assembly routine.

## Risks

MD5 requires little-endian message words; the big-endian path uses byte-reversed loads while little-endian can load directly. Round constants are embedded as signed high/low immediates, so editing them is error-prone. The block count and pointer advancement differ between endian paths and must remain synchronized.

## Test and Build Signals

Build signals include successful PowerPC assembly across endian configurations. Runtime signals include MD5 known-answer tests for empty, short, one-block, and multi-block messages, plus generic-vs-arch transform comparisons over randomized complete blocks.
