# Research: sources/linux/arch/x86/crypto/cast5_avx_glue.c

## Purpose
This glue module exposes AVX-accelerated CAST5 ECB and CBC skcipher implementations to the Linux crypto API. It routes bulk work into 16-block assembly helpers and falls back to the scalar CAST5 core for leftover blocks and CBC encryption.

## Important APIs and Data Structures
- `struct skcipher_alg cast5_algs[]` registers `ecb(cast5)` and `cbc(cast5)` driver variants with priority 200.
- `cast5_setkey_skcipher()` forwards key setup to `cast5_setkey(&tfm->base, ...)`.
- Assembly entry points: `cast5_ecb_enc_16way`, `cast5_ecb_dec_16way`, `cast5_cbc_dec_16way`.
- Scalar fallbacks: `__cast5_encrypt` and `__cast5_decrypt`.
- The file relies heavily on the walker macros from `ecb_cbc_helpers.h`.

## Control Flow
- Module init checks `cpu_has_xfeatures(XFEATURE_MASK_SSE | XFEATURE_MASK_YMM, ...)` before registration.
- ECB encrypt/decrypt start a skcipher walk, process as many 16-block chunks as possible with AVX, then finish remaining single blocks with scalar CAST5.
- CBC encrypt never uses the AVX helper; it iterates block-by-block because CBC encryption is serial.
- CBC decrypt uses the 16-way AVX routine for bulk work, then a scalar decrypt fallback for the tail.

## Dependencies
- Crypto core headers: `crypto/algapi.h`, `crypto/cast5.h`, `linux/crypto.h`.
- FPU-assisted walk helpers from local header `ecb_cbc_helpers.h`.
- CPU extended-state support for SSE and YMM state.

## Integration Points
- Registered under driver names `ecb-cast5-avx` and `cbc-cast5-avx`.
- Consumes the generic `struct cast5_ctx` produced by the shared CAST5 key schedule.
- Depends on matching assembly objects to provide the parallel entry points.

## Risks
- AVX availability is guarded only at module load; mismatched build/runtime CPU assumptions would surface as load failure.
- CBC encrypt remains scalar, so performance expectations should not assume symmetric acceleration between encrypt and decrypt.
- Correctness depends on `ecb_cbc_helpers.h` handling in-place CBC decrypt safely.

## Test/Build Signals
- Successful build requires the CAST5 core symbols and the AVX assembly object to link.
- Runtime signal is successful `crypto_register_skciphers()` after xfeature probing.
- Good validation targets are ECB/CBC known-answer tests, in-place CBC decrypt, and mixed-size inputs that cross the 16-block threshold.
