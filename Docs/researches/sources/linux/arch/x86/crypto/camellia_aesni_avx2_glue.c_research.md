# Research: sources/linux/arch/x86/crypto/camellia_aesni_avx2_glue.c

## Purpose
This file registers the AVX2/AES-NI Camellia skcipher implementations and routes ECB/CBC requests to the widest available assembly helpers first. It is the 32-way Camellia glue layer for x86.

## Important APIs/Data Structures
- Assembly dependencies: `camellia_ecb_enc_32way`, `camellia_ecb_dec_32way`, `camellia_cbc_dec_32way`.
- Fallback helpers from other Camellia layers: `camellia_ecb_enc_16way`, `camellia_ecb_dec_16way`, `camellia_cbc_dec_16way`, `camellia_enc_blk_2way`, `camellia_dec_blk_2way`, `camellia_decrypt_cbc_2way`, `camellia_enc_blk`, `camellia_dec_blk`.
- Registered algorithms: `ecb(camellia)` / `ecb-camellia-aesni-avx2` and `cbc(camellia)` / `cbc-camellia-aesni-avx2`.

## Control Flow
- `camellia_setkey` delegates to the shared `__camellia_setkey`.
- ECB encrypt/decrypt walk requests in descending width order: 32-way, 16-way, 2-way, then scalar.
- CBC encrypt remains scalar because the chaining dependency prevents parallel encryption here.
- CBC decrypt uses 32-way first, then 16-way, then a 2-way CBC helper, then scalar block decrypt.
- Module init checks `AVX`, `AVX2`, `AES`, and `OSXSAVE`, then validates YMM xfeature support before registration.

## Dependencies
- Includes `camellia.h` and `ecb_cbc_helpers.h`.
- Depends on both this module's AVX2 assembly object and the lower-width Camellia implementations.
- Uses the Linux skcipher registration and x86 feature-probing infrastructure.

## Integration Points
- Registers skcipher algorithms through `crypto_register_skciphers`.
- Shares `struct camellia_ctx` and key schedule generation with the generic Camellia glue.
- Positions itself above the AVX implementation via a higher driver priority.

## Risks
- Correctness across width transitions depends on all block helpers sharing the same ciphertext ordering and CBC chaining semantics.
- The file locally declares the 32-way symbols instead of extending `camellia.h`, which increases the chance of declaration drift.
- In CBC decrypt, the 32-way and 16-way helpers must behave identically for in-place buffers or transitions can corrupt output.

## Test/Build Signals
- Driver priority `500` signals that this module should supersede the AVX Camellia implementation when both are present.
- Feature checks mirror the assembly file's AVX2 assumptions and are an important safety gate.
- The algorithm registration is limited to skciphers, reflecting that the single-block cipher API stays with the generic x86 Camellia module.
