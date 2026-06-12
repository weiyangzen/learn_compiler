# Research: sources/linux/arch/arm64/crypto/sm4-ce-gcm-glue.c

## Purpose
This file registers the SM4-GCM arm64 Crypto Extension backend as a Linux AEAD algorithm. It prepares the SM4 key schedule and PMULL GHASH table, hashes associated data, streams payload blocks through the fused assembly kernel, and appends or verifies tags.

## Important APIs/Data Structures
- `struct sm4_gcm_ctx` contains `struct sm4_ctx key` plus a 4-entry GHASH table buffer.
- Key routines are `gcm_setkey`, `gcm_setauthsize`, `gcm_calculate_auth_mac`, `gcm_crypt`, `gcm_encrypt`, and `gcm_decrypt`.
- The assembly interface consists of `sm4_ce_pmull_ghash_setup`, `pmull_ghash_update`, `sm4_ce_pmull_gcm_enc`, and `sm4_ce_pmull_gcm_dec`.

## Control Flow
- `gcm_setkey` expands the SM4 key and precomputes the GHASH table inside one SIMD-protected region.
- `gcm_setauthsize` accepts 4-, 8-, and 12-16-byte tags, matching common GCM policy.
- `gcm_calculate_auth_mac` walks associated data, buffering short fragments until a whole GHASH block is available, and zero-pads the tail before the final update.
- `gcm_crypt` initializes the GHASH accumulator, encodes the authenticated lengths block, constructs the GCM IV from the 12-byte nonce plus counter value `2`, and repeatedly invokes the chosen assembly encrypt/decrypt kernel on each walk chunk.
- Encrypt appends the resulting tag after ciphertext; decrypt recomputes the tag and returns `-EBADMSG` if it differs from the source tag.
- Init refuses registration when `PMULL` is missing even if SM4 is present.

## Dependencies
- Uses `asm/simd.h`, crypto AEAD and skcipher walk helpers, scatterwalk support, and generic SM4 definitions.
- Consumes SM4 CE assembly from both `sm4-ce-core.S` and `sm4-ce-gcm-core.S`.

## Integration Points
- Registers `gcm(sm4)` as a synchronous AEAD algorithm with block-aligned chunking semantics.
- Shares the generic Linux GCM request contract and thus plugs into any subsystem using AEAD APIs.
- The IV handling assumes the standard 96-bit GCM IV layout used by callers.

## Risks
- AAD hashing is performed separately from payload processing, so any mismatch between length accounting and assembly finalization will break tags.
- The code uses `walk->total` to derive the lengths block; changes to request sizing semantics need careful review for decrypt paths where `cryptlen` includes the tag.
- The tag comparison uses `crypto_memneq` as expected; callers rely on receiving `-EBADMSG` only after the whole request has been processed.

## Test/Build Signals
- `module_cpu_feature_match(SM4, sm4_ce_gcm_init)` plus the explicit `PMULL` check are the key runtime build gates.
- `MODULE_DEVICE_TABLE(cpu, sm4_ce_gcm_cpu_feature)` advertises the PMULL dependency for module autoload decisions.
- GCM AEAD self-tests, especially short AAD and tail cases, are the main correctness signal.
