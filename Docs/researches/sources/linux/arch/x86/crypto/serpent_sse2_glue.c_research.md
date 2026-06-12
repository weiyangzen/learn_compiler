# Research: sources/linux/arch/x86/crypto/serpent_sse2_glue.c

## Purpose
This module registers the SSE2 Serpent skcipher implementations and provides the baseline SIMD mode wrappers used on x86 systems without AVX support.

## Important APIs and Data Structures
- `struct skcipher_alg serpent_algs[]` registers `ecb(serpent)` and `cbc(serpent)` at priority 400.
- `serpent_setkey_skcipher()` delegates to `__serpent_setkey`.
- Width-independent SIMD interface comes from `serpent-sse2.h` via `serpent_enc_blk_xway` and `serpent_dec_blk_xway`.
- `serpent_decrypt_cbc_xway()` handles in-place CBC decrypt safety for SIMD batches.

## Control Flow
- `serpent_sse2_init()` loads only when `boot_cpu_has(X86_FEATURE_XMM2)` is true.
- ECB encrypt/decrypt walk requests in `SERPENT_PARALLEL_BLOCKS` chunks, then finish scalar tails.
- CBC encrypt is scalar and serial.
- CBC decrypt uses `serpent_decrypt_cbc_xway()` for SIMD chunks so earlier ciphertext blocks are preserved for XOR chaining, then falls back to scalar decrypt.

## Dependencies
- Generic Serpent core and scalar block routines.
- SSE2 width-selection header `serpent-sse2.h`.
- Shared walker/FPU helpers from `ecb_cbc_helpers.h`.

## Integration Points
- Driver names are `ecb-serpent-sse2` and `cbc-serpent-sse2`.
- Serves as the lowest-priority SIMD Serpent driver in this subset, below AVX and AVX2.
- Works across both 32-bit and 64-bit builds through the header abstraction.

## Risks
- The custom CBC decrypt helper must preserve ciphertext correctly when `dst == src`.
- Build-time width selection means bugs can be architecture-specific and easy to miss if only one arch is tested.
- Lower priority means this code may be less exercised on modern hardware even though it remains the fallback for older x86 systems.

## Test/Build Signals
- Build success should be checked on both x86_32 and x86_64 configs.
- Functional tests should cover SIMD-width boundaries, in-place CBC decrypt, and fallback to scalar tails.
