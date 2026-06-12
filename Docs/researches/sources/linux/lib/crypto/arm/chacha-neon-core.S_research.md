# Research: sources/linux/lib/crypto/arm/chacha-neon-core.S

## Purpose
This ARM NEON assembly file implements accelerated ChaCha and HChaCha block operations. It provides one-block and four-block XOR helpers and a NEON HChaCha transform.

## Important APIs/data structures
Exported entry points are `chacha_block_xor_neon()`, `hchacha_block_neon()`, and `chacha_4block_xor_neon()`. A local `chacha_permute` helper operates on one state in `q0-q3`. Tables include `.Lctrinc` for four parallel counters, `.Lrol8_table` for 8-bit rotates, and `.Lpermute` for partial-block output handling.

## Control flow
`chacha_permute` applies repeated double rounds using NEON vector adds, XORs, rotates, and row shuffles. `chacha_block_xor_neon()` loads one state, preserves the original state, permutes it, adds the original state, XORs 64 bytes of input, and stores output. `hchacha_block_neon()` permutes a state and stores words 0..3 and 12..15. `chacha_4block_xor_neon()` duplicates one state into four lanes, offsets counters, performs rounds in parallel, re-interleaves words, XORs up to four blocks, and handles partial final blocks with table permutations and overlapping stores.

## Dependencies
It depends on NEON, ARM assembler/linkage support, and a C caller that has entered kernel SIMD context.

## Integration points
`arm/chacha.h` declares these symbols and chooses them when kernel-mode NEON is enabled and usable.

## Risks
Partial-block handling is complex and sensitive to `nbytes` bounds. Counter lane setup must match the C wrapper's state counter update. NEON usage outside SIMD-safe context would corrupt kernel/user state.

## Test/build signals
Tests should cover ChaCha12 and ChaCha20, lengths from 1 to 256 bytes, four-block boundaries, in-place buffers, and HChaCha outputs against generic or scalar ARM implementations.
