# Research: sources/linux/include/crypto/internal/cipher.h

## Purpose
This header defines the internal single-block cipher transform wrapper and helpers for allocating, cloning, spawning, keying, and invoking legacy `cipher_alg` implementations.

## Important APIs and Data Structures
`struct crypto_cipher` wraps `struct crypto_tfm`. `struct crypto_cipher_spawn` wraps `struct crypto_spawn`. Helpers expose tfm conversion, algorithm metadata, flags, block size, alignmask, and spawn allocation.

## Control Flow
Consumers allocate a cipher with `crypto_alloc_cipher()`, set the key through `crypto_cipher_setkey()`, and process one block at a time with `crypto_cipher_encrypt_one()` or `crypto_cipher_decrypt_one()`. Templates can grab and spawn child ciphers, and callers can clone a cipher transform with `crypto_clone_cipher()`.

## Dependencies
The header depends on `crypto/algapi.h` and the generic crypto transform model. It uses legacy `cipher_alg` callbacks rather than skcipher scatterlist requests.

## Integration Points
Mode implementations, simple skcipher templates, and low-level algorithms use this interface when they need raw block encryption/decryption. It also underpins helper wrappers in internal skcipher code.

## Risks
This interface processes exactly one block per call, so callers must enforce block-size multiples externally. Misusing flags or key setup can propagate crypto transform errors. Legacy cipher APIs are easy to confuse with skcipher APIs, which handle IVs and scatterlists.

## Test and Build Signals
Build signals are block cipher providers and templates compiling against `cipher_alg`. Runtime signals include setkey validation, per-block known-answer tests, clone behavior, and wrappers producing the same output as direct cipher operations.
