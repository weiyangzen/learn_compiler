# Research: sources/linux/include/crypto/serpent.h

## Purpose
This header defines Serpent block cipher constants, context storage, key setup, and single-block encrypt/decrypt entry points.

## Important APIs and Data Structures
Constants define key size range, expanded key words, and 16-byte block size. `struct serpent_ctx` stores the expanded key. APIs include `__serpent_setkey()`, `serpent_setkey()`, `__serpent_encrypt()`, and `__serpent_decrypt()`.

## Control Flow
Cipher providers set up the expanded key from caller key material, then process individual 16-byte blocks through encrypt or decrypt helpers. The `crypto_tfm` setkey wrapper adapts the low-level context to the crypto API.

## Dependencies
The header depends on Linux integer and crypto transform types.

## Integration Points
Serpent skcipher modes and architecture-optimized variants use this common context and helper contract.

## Risks
The minimum key size is zero in this header, so setkey implementations must enforce actual algorithm policy where needed. Expanded-key layout must remain compatible across generic and accelerated implementations.

## Test and Build Signals
Signals include Serpent known-answer tests, key length validation, encrypt/decrypt inverse tests, and mode tests using the Serpent block primitive.
