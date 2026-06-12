# Research: sources/linux/arch/arm/crypto/ghash-ce-glue.c

## Purpose
Implements the CryptoAPI AEAD wrapper for ARMv8 crypto-extension AES-GCM and RFC4106 GCM, using the PMULL assembly backend for combined encryption and GHASH.

## Important APIs/data structures
- `struct gcm_key`: stores expanded AES key material, hash subkey powers, rounds, and RFC4106 nonce storage.
- Assembly hooks: `pmull_ghash_update_p64`, `pmull_gcm_encrypt/decrypt`, `pmull_gcm_enc_final`, `pmull_gcm_dec_final`.
- Key/auth helpers: `ghash_reflect()`, `gcm_aes_setkey()`, `gcm_aes_setauthsize()`, `gcm_update_mac()`, `gcm_calculate_auth_mac()`.
- Data-path handlers: `gcm_encrypt()`, `gcm_decrypt()`, `gcm_aes_encrypt/decrypt()`, `rfc4106_setkey()`, `rfc4106_encrypt/decrypt()`.
- Lifecycle: `ghash_ce_mod_init()`, `ghash_ce_mod_exit()`.

## Control flow
Key setup derives the AES round keys, computes the GHASH subkey from AES encryption of the zero block, and precomputes reflected key material for PMULL. Encryption/decryption first walk associated data into the GHASH accumulator, then iterate over payload blocks with `skcipher_walk_aead_*` while the assembly backend performs coupled AES-CTR and GHASH updates. Finalization handles any tail bytes through a bounce buffer when required, appends or verifies the authentication tag, and folds in the length block. RFC4106 wrappers splice the per-key nonce and per-request IV before calling the common GCM paths.

## Dependencies
Depends on CryptoAPI AEAD/GCM/GHASH helpers, generic AES library support, scatterwalks, HWCAP feature bits, and ARM NEON support. It is tightly coupled to `ghash-ce-core.S`.

## Integration points
Registers high-priority `gcm(aes)` and `rfc4106(gcm(aes))` implementations under driver names ending in `-ce`. It is selected by `CONFIG_CRYPTO_GHASH_ARM_CE` and linked with the PMULL assembly backend by the arch crypto Makefile.

## Risks
Associated-data length accounting, tail buffering, and tag verification are the critical correctness boundaries. Because the backend combines encryption and authentication, a mismatch between walk boundaries and assembly expectations can corrupt both outputs. Runtime gating requires both `HWCAP_NEON` and `HWCAP2_PMULL`.

## Test/build signals
Build depends on `CONFIG_CRYPTO_GHASH_ARM_CE`. Runtime registration returns `-ENODEV` unless both NEON and PMULL are advertised. Module aliases explicitly expose `gcm(aes)` and `rfc4106(gcm(aes))`.
