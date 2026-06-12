# Research: sources/linux/arch/arm64/kernel/vdso/vgetrandom-chacha.S

## Purpose
- Implements the vDSO’s arm64 ChaCha20 block function used by the getrandom fast path.
- Generates ChaCha20 keystream blocks without using the stack.

## Important APIs/Data Structures
- `__arch_chacha20_blocks_nostack(uint8_t *dst, const uint8_t *key, uint32_t *counter, size_t nblocks)` is the exported routine.
- Uses NEON/SIMD registers `v0-v18` to hold the ChaCha state, working copies, and rotation temporaries.
- Hardcodes the `"expand 32-byte k"` constant and a zero nonce with an 8-byte counter.

## Control Flow
- Loads the constant, key, and counter into vector registers.
- For each requested 64-byte block, copies the initial state, performs 20 rounds as 10 double-rounds, adds the original state back, stores 64 output bytes, increments the counter, and repeats.
- At the end, stores the updated counter and zeroes sensitive vector registers before returning.

## Dependencies
- Depends on arm64 SIMD/NEON availability in the calling environment and vDSO linkage exporting the routine to `vgetrandom.c`.

## Integration Points
- Used by the vDSO getrandom implementation when the platform has FPSIMD support.
- Part of the user-mapped vDSO, so it must obey userspace ABI rules such as avoiding callee-saved `d8-d15`.

## Risks
- This is performance-critical crypto-like code in assembly; subtle register or lane mistakes would be hard to detect and could corrupt random output.
- The no-stack design is intentional to keep the vDSO leaf-like and avoid extra ABI complexity.

## Test/Build Signals
- Comments explicitly document the ABI and the reason for avoiding `d8-d15`.
- `emit_aarch64_feature_1_and` indicates architecture note integration similar to other vDSO assembly objects.
