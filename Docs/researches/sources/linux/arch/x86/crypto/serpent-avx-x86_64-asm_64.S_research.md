# Research: sources/linux/arch/x86/crypto/serpent-avx-x86_64-asm_64.S

## Purpose
This file implements the x86_64 AVX Serpent fast path, encrypting or decrypting eight 128-bit blocks in parallel and exposing ECB/CBC decrypt wrappers for the crypto glue layer.

## Important APIs and Data Structures
- Internal workers: `__serpent_enc_blk8_avx`, `__serpent_dec_blk8_avx`.
- Exported entry points: `serpent_ecb_enc_8way_avx`, `serpent_ecb_dec_8way_avx`, `serpent_cbc_dec_8way_avx`.
- Extensive macro set for Serpent S-boxes and inverse S-boxes: `S0_1`..`S7_2`, `SI0_1`..`SI7_2`.
- Round-key helpers: `K2`, `LK2`, `KL2`, plus transposition helpers.
- Byte-swap mask `.Lbswap128_mask` and shared AVX load/store helper include.

## Control Flow
- Wrapper entry points load eight blocks, invoke the internal encrypt/decrypt worker, then store results or CBC-postprocess them.
- The internal workers transpose input blocks into Serpent bit-slice form, iterate through the 32-round key schedule using S-box macros and linear transforms, then transpose results back and byte-swap to memory order.
- ECB wrappers only store the transformed blocks; the CBC wrapper XORs them with the previous ciphertext stream before storing.

## Dependencies
- `glue_helper-asm-avx.S` for bulk load/store/CBC store macros.
- Kernel linkage, frame, and CFI annotation headers.
- `struct serpent_ctx` key schedule layout from the generic Serpent implementation.

## Integration Points
- Called by `serpent_avx_glue.c` directly and by `serpent_avx2_glue.c` as an 8-block fallback.
- Exported symbols allow other modules in the x86 crypto subtree to reuse this width-specific implementation.
- Requires FPU/xstate handling in C glue before entry.

## Risks
- The implementation is highly macro-dense and bit-sliced; small maintenance mistakes can break many rounds at once.
- It assumes exact key schedule layout and endian handling from the generic Serpent code.
- CBC handling depends on lane ordering matching the helper include’s XOR pattern.

## Test/Build Signals
- Successful assembly and linkage depend on AVX-capable x86_64 kernel builds.
- Good validation includes 8-block-aligned ECB/CBC decrypt, odd tails via C fallbacks, and cross-checking against scalar Serpent.
- Because AVX2 glue reuses these symbols for fallback, regressions here can affect multiple registered drivers.
