# Research: sources/linux/arch/arm64/crypto/ghash-ce-glue.c

## Purpose
This file exposes the ARMv8 AES-GCM/PMULL backend as Linux AEAD algorithms. It prepares AES round keys and reflected GHASH powers, manages associated-data hashing, drives scatterwalk-based encryption/decryption, and registers both plain GCM and RFC4106 variants.

## Important APIs/Data Structures
- `struct arm_ghash_key` stores the raw hash subkey `k` and four reflected powers `h[4][2]`.
- `struct gcm_aes_ctx` bundles the prepared AES encrypt key, RFC4106 salt/nonce, and GHASH tables.
- Key entry points are `gcm_aes_setkey`, `rfc4106_setkey`, `gcm_aes_setauthsize`, `rfc4106_setauthsize`, `gcm_aes_encrypt`, `gcm_aes_decrypt`, `rfc4106_encrypt`, and `rfc4106_decrypt`.
- Helper routines `ghash_reflect`, `gcm_update_mac`, and `gcm_calculate_auth_mac` bridge generic scatterwalk data into the PMULL assembly API.

## Control Flow
- `gcm_aes_setkey` prepares the AES encryption schedule, computes `H = E(K, 0^128)`, stores a generic-format copy for fallback use, and derives four reflected GHASH powers.
- `gcm_calculate_auth_mac` walks only the associated-data segment, chunking and zero-padding into GHASH block boundaries before calling `pmull_ghash_update_p64`.
- `gcm_encrypt` initializes the GHASH accumulator and length block, derives the initial counter, then repeatedly calls `pmull_gcm_encrypt` on walk chunks; the final tag is copied behind ciphertext.
- `gcm_decrypt` mirrors the same walk but pulls the stored tag first and returns `-EBADMSG` if `pmull_gcm_decrypt` reports authentication failure.
- RFC4106 wrappers splice the per-key nonce with the packet IV and adjust the authenticated-data length convention required by IPsec.
- Module init registers two AEAD algorithms only when `ASIMD` and `PMULL` are available.

## Dependencies
- Uses generic AES, GHASH, GCM, GF128, and AEAD/skcipher helper headers from the crypto subsystem.
- Consumes `pmull_ghash_update_p64`, `pmull_gcm_encrypt`, and `pmull_gcm_decrypt` from `ghash-ce-core.S`.
- Depends on scatterwalk helpers and `scoped_ksimd()` for safe SIMD use in kernel context.

## Integration Points
- Registers `gcm(aes)` and `rfc4106(gcm(aes))` with higher priority than generic implementations on supported CPUs.
- Interacts with IPsec via RFC4106-specific IV and associated-data handling.
- Preserves compatibility with generic crypto self-tests through standard AEAD request semantics and authsize validation.

## Risks
- GHASH precomputation and byte reflection must stay consistent with the assembly multiply layout; any mismatch breaks all tags.
- The code copies short final chunks into temporary buffers for in-place operation; mistakes here can corrupt tails or tags.
- Decrypt authentication happens while processing walk data; changing error propagation must preserve the current `-EBADMSG` contract.
- RFC4106 wrappers must keep nonce and assoclen conventions exact or they will interoperate incorrectly with peer implementations.

## Test/Build Signals
- `MODULE_ALIAS_CRYPTO` and `MODULE_DEVICE_TABLE(cpu, ghash_cpu_feature)` tie this backend into feature-based module selection.
- `ghash_ce_mod_init` explicitly gates on `ASIMD` and `PMULL`, so unsupported systems skip registration cleanly.
- Standard kernel AEAD tests for GCM and RFC4106 are the primary runtime correctness signal.
