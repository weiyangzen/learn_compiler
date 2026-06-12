# Research: sources/linux/lib/crypto/arm64/sha3-ce-core.S

## Purpose

This file implements the arm64 SHA-3/Keccak absorb and permutation core using ARMv8.2 SHA-3 Crypto Extension instructions.

## Important APIs/Data Structures

The exported entry point is `sha3_ce_transform(struct sha3_state *state, const u8 *data, size_t nblocks, size_t block_size)`. It defines instruction macros for `eor3`, `rax1`, `bcax`, and `xar`, and uses `.Lsha3_rcon` for the 24 Keccak round constants.

## Control Flow

The function loads the 25-lane Keccak state, then loops over input blocks. It absorbs only the lanes covered by `block_size`, supporting SHA3-512, SHA3-384, SHA3-256/SHAKE256, SHA3-224, and SHAKE128 rates. It then runs 24 Keccak-f rounds using SHA-3 helper instructions and stores the updated state after all blocks are processed.

## Dependencies

It depends on `<linux/linkage.h>`, `<asm/assembler.h>`, and assembler/CPU support for SHA-3 extension encodings emitted via `.inst`.

## Integration Points

`sources/linux/lib/crypto/arm64/sha3.h` calls this function from `sha3_absorb_blocks()` and also uses it with a zero block to implement `sha3_keccakf()`.

## Risks

`block_size` must be one of the supported rates; unsupported values could absorb the wrong lanes. The hand-encoded instructions and round constants are correctness-critical. SIMD gating is required.

## Test and Build Signals

Signals include SHA3-224/256/384/512 and SHAKE known-answer tests, direct Keccak-f parity through the zero-block wrapper, and fallback tests on CPUs without SHA3 support.
