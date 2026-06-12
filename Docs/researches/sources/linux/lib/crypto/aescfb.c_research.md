# Research: sources/linux/lib/crypto/aescfb.c

## Purpose
This file implements a minimal AES-CFB library mode on top of the AES block encryption API. It supports encryption, decryption, in-place operation, and optional self-tests using known vectors.

## Important APIs/data structures
The exported APIs are `aescfb_encrypt(const struct aes_enckey *key, u8 *dst, const u8 *src, int len, const u8 iv[AES_BLOCK_SIZE])` and `aescfb_decrypt(...)`. Self-test data is stored in `aescfb_tv[]`, which includes plaintext, ciphertext, key, IV, key length, and message length fields.

## Control flow
Encryption keeps the current feedback value in `v`, encrypts it to a keystream block, XOR-copies plaintext to ciphertext, then uses the produced ciphertext as the next feedback block. Decryption precomputes the next keystream before XORing when more than one block remains, preserving correct behavior for in-place decryption where `dst == src`. Both paths zero stack keystream buffers before returning.

## Dependencies
The implementation depends on `<crypto/aes.h>` for AES key and encryption APIs and `<crypto/utils.h>` for `crypto_xor_cpy()`. The module layer provides export and init/exit hooks.

## Integration points
It is built as `libaescfb.o` under `CONFIG_CRYPTO_LIB_AESCFB`, which selects AES and crypto utility support. Consumers must prepare an encryption key with `aes_prepareenckey()`.

## Risks
The `int len` API does not explicitly reject negative values; callers are expected to pass valid nonnegative lengths. CFB IV reuse remains a cryptographic caller risk. The loop advances pointers by full block size even for a final partial block, which is safe only because it exits immediately.

## Test/build signals
When `CONFIG_CRYPTO_SELFTESTS` is enabled, `libaescfb_init()` tests AES-128/192/256 vectors, partial-block lengths, and in-place encrypt/decrypt. Build depends on `CONFIG_CRYPTO_LIB_AESCFB`.
