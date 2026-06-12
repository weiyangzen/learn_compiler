# Research: sources/linux/lib/crypto/arm64/chacha-neon-core.S

## Purpose

This arm64 assembly file implements NEON accelerated ChaCha and HChaCha block functions, including a four-block parallel ChaCha path for bulk encryption.

## Important APIs/Data Structures

The exported symbols are `chacha_block_xor_neon()`, `chacha_4block_xor_neon()`, and `hchacha_block_neon()`. A local `chacha_permute` helper performs the round permutation. The code operates on `struct chacha_state`, destination/source byte buffers, round count, and byte count for partial output.

## Control Flow

Single-block ChaCha loads state, runs the configured rounds, adds the original state, xors with source bytes, and stores output. HChaCha runs the permutation and writes the selected output words without xor. The four-block path builds four counter-adjacent states, interleaves vectorized quarter rounds, xors keystream with input, handles full and partial lengths, and returns after storing up to the requested byte count.

## Dependencies

It includes `<linux/linkage.h>`, `<asm/assembler.h>`, and `<asm/cache.h>`. It requires ASIMD and valid kernel SIMD ownership from the caller.

## Integration Points

`sources/linux/lib/crypto/arm64/chacha.h` declares these symbols and dispatches to them from `chacha_crypt_arch()` and `hchacha_block_arch()` when `have_neon` and `crypto_simd_usable()` are true.

## Risks

Counter advancement and partial-block handling are correctness-critical. The four-block code must match generic ChaCha for all byte counts and round counts. SIMD entry restrictions must be respected.

## Test and Build Signals

Signals include ChaCha20 and XChaCha/HChaCha known-answer vectors, tests for lengths around 64-byte boundaries and the 4-block stride, in-place xor tests, and fallback parity when ASIMD is unavailable.
