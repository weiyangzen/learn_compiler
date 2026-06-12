# Research: sources/linux/lib/crypto/aesgcm.c

## Purpose
This file implements a compact AES-GCM library using AES-CTR encryption and GHASH authentication. It exports key expansion, encryption, and authenticated decryption helpers.

## Important APIs/data structures
Exported APIs are `aesgcm_expandkey()`, `aesgcm_encrypt()`, and `aesgcm_decrypt()`. The main data structure is `struct aesgcm_ctx`, containing an AES encryption key, GHASH key, and authentication tag size. Static test vectors in `aesgcm_tv[]` cover key sizes, associated data, plaintext/ciphertext sizes, and tags.

## Control flow
Key expansion validates the tag size, prepares the AES encryption key, encrypts an all-zero block to produce the GHASH hash subkey, and prepares the GHASH key. Encryption initializes a 96-bit IV counter, runs CTR mode starting at counter value 2, then authenticates associated data and ciphertext and emits the tag. Decryption authenticates ciphertext first using a constant-time comparison; only on success does it run CTR to produce plaintext.

## Dependencies
The file depends on `<crypto/gcm.h>` for AES-GCM and GHASH types, `<crypto/utils.h>` for XOR and constant-time comparison helpers, and AES/GHASH library functions.

## Integration points
It is built under `CONFIG_CRYPTO_LIB_AESGCM`, which selects AES, GF128HASH, and utility support. GHASH may dispatch to architecture code such as ARM `gf128hash.h` and `ghash-neon-core.S`.

## Risks
The implementation assumes 12-byte IVs and does not manage nonce uniqueness; callers must prevent IV reuse. `int` lengths keep counter overflow impossible as commented, but widening length types would require revalidation. Failed authentication must not leak plaintext.

## Test/build signals
With `CONFIG_CRYPTO_SELFTESTS`, `libaesgcm_init()` runs vectors across AES-128/192/256, associated data, long plaintext, and in-place decrypt/encrypt. Build requires AES and GHASH libraries.
