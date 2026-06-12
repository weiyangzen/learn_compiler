# Research: sources/linux/arch/arm64/crypto/sm4-neon-core.S

## Purpose
This assembly file implements the fallback arm64 NEON SM4 backend that does not require the dedicated SM4 instructions. It uses table lookups and vectorized linear transforms to accelerate ECB, CBC decrypt, and CTR modes on CPUs with NEON but without the Crypto Extension SM4 feature.

## Important APIs/Data Structures
- Exported entry points are `sm4_neon_crypt`, `sm4_neon_cbc_dec`, and `sm4_neon_ctr_crypt`.
- The file defines a software SM4 round macro `ROUND4` and a dual-lane `ROUND8`, driven by the generic `crypto_sm4_sbox` table.
- Macros such as `transpose_4x4`, `rotate_clockwise_4x4`, and their two-lane variants reorganize data so multiple blocks can be processed in parallel.
- `RKEY` holds four round keys at a time, while `RIV` carries CBC/CTR state.

## Control Flow
- `sm4_neon_crypt` loads the S-box table, processes eight-block groups with `ld4`/transpose-based lane packing, falls back to four-block groups, then handles 1-3 block tails by transposing partial state into a 4-lane format.
- `sm4_neon_cbc_dec` decrypts ciphertext batches without the SM4 instruction, rotates the output layout back, XORs with the previous ciphertext or IV, and updates the caller IV.
- `sm4_neon_ctr_crypt` constructs counters, transposes them into the round engine's preferred layout, encrypts them, XORs with input, and writes back the incremented counter.
- All three paths reset the round-key pointer after each unrolled round batch so the next block group can reuse the same schedule.

## Dependencies
- Includes `linux/linkage.h` and `asm/assembler.h`.
- Uses the exported `crypto_sm4_sbox` table from the generic SM4 implementation.
- Requires NEON/ASIMD but not the arm64 SM4 instructions.

## Integration Points
- Called from `sm4-neon-glue.c`, which uses the generic SM4 key expander and wraps requests in `scoped_ksimd()`.
- Provides lower-priority SM4 acceleration than the Crypto Extension backend, allowing feature-based fallback on mixed hardware.

## Risks
- This backend reimplements the SM4 round in software vector code, so correctness depends on the transpose/rotation layout staying aligned with round-key consumption.
- Tail handling for 1-3 blocks is more complex than the full eight-block path and is a likely regression point.
- Because CBC encrypt is not implemented here, higher-level code must continue to mix software and NEON paths correctly.

## Test/Build Signals
- The glue layer registers this backend at lower priority, so it is mainly exercised on systems without SM4 instructions.
- Link-time dependencies on `crypto_sm4_sbox` and explicit symbol declarations catch most ABI issues.
- Skcipher self-tests for ECB/CBC/CTR over SM4 are the main runtime validation path.
