# Research: sources/linux/arch/x86/crypto/sm4_aesni_avx2_glue.c

## Purpose
This module registers AVX2/AES-NI-accelerated SM4 skcipher drivers and reuses the shared AVX C helpers for ECB, CBC decrypt, and CTR processing with 16-block assembly callbacks.

## Important APIs and Data Structures
- `struct skcipher_alg sm4_aesni_avx2_skciphers[]` registers `ecb(sm4)`, `cbc(sm4)`, and `ctr(sm4)` at priority 500.
- `sm4_skcipher_setkey()` expands keys via `sm4_expandkey`.
- Assembly callbacks:
  - `sm4_aesni_avx2_ctr_enc_blk16`
  - `sm4_aesni_avx2_cbc_dec_blk16`
- Shared helper entry points from `sm4-avx.h`:
  - `sm4_avx_ecb_encrypt`
  - `sm4_avx_ecb_decrypt`
  - `sm4_avx_cbc_decrypt`
  - `sm4_avx_ctr_crypt`

## Control Flow
- `sm4_init()` requires AVX, AVX2, AES, OSXSAVE, and YMM xstate support before registration.
- ECB mode is handled entirely by the shared AVX C helper layer using the standard SM4 round keys.
- CBC decrypt and CTR call shared helper walkers with `SM4_CRYPT16_BLOCK_SIZE` and the AVX2 assembly callbacks.
- CBC encrypt deliberately reuses the scalar `sm4_cbc_encrypt` helper rather than a vectorized encrypt path.

## Dependencies
- Generic SM4 key schedule from `crypto/sm4.h`.
- AVX helper interface from `sm4-avx.h`.
- Linux skcipher API and x86 FPU/xstate support.

## Integration Points
- Driver names: `ecb-sm4-aesni-avx2`, `cbc-sm4-aesni-avx2`, `ctr-sm4-aesni-avx2`.
- Depends on `sm4_aesni_avx_glue.c` for shared C helper implementations.
- Uses `walksize` and `chunksize` fields to steer crypto API batching.

## Risks
- The module spans three modes with mixed scalar/vector responsibilities, so assumptions about which path is accelerated can be misleading.
- Because it reuses AVX helper code, AVX-layer bugs can affect AVX2 mode wrappers too.
- CTR correctness depends on assembly callbacks updating IV state exactly as the shared helper expects.

## Test/Build Signals
- Build requires both this file and the shared AVX helper module to link.
- Runtime tests should cover ECB, CBC, and CTR, including inputs that trigger shared-helper tail handling below 16 blocks.
- Module load logs distinguish missing instruction support from missing xstate support.
