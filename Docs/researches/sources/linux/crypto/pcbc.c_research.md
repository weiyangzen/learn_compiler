# Research: sources/linux/crypto/pcbc.c

## Purpose
Implements the PCBC chaining mode as a skcipher template. It wraps a single-block cipher and performs the propagating XOR bookkeeping needed so each block depends on both the previous plaintext and ciphertext.

## Important APIs/data structures
The code is organized around separate segment and in-place helpers for encrypt and decrypt: `crypto_pcbc_encrypt_segment()`, `crypto_pcbc_encrypt_inplace()`, `crypto_pcbc_decrypt_segment()`, and `crypto_pcbc_decrypt_inplace()`. The top-level request handlers are `crypto_pcbc_encrypt()` and `crypto_pcbc_decrypt()`, and `crypto_pcbc_create()` hooks the mode into the template system.

## Control flow
For encryption, the current IV is XORed with the source block, the child cipher encrypts that value, and the IV is replaced with ciphertext XOR plaintext for the next block. Decryption does the inverse: it caches the ciphertext or plaintext as needed, decrypts a block with the child cipher, XORs with the current IV, then updates the IV to preserve the PCBC propagation rule. The request handlers choose the in-place or separate-buffer path based on whether source and destination alias, and the template registration code exposes the mode as `pcbc(...)`.

## Dependencies
Depends on the internal cipher and skcipher APIs plus the generic template helpers in `crypto/algapi.h`. Unlike LRW or seqiv, it operates directly on `crypto_cipher` single-block primitives rather than delegating to a subordinate multi-block skcipher instance.

## Integration points
This file lets any compatible block cipher be surfaced as a PCBC skcipher instance. It is consumed through the generic template mechanism and can therefore be instantiated anywhere a kernel caller or test harness requests the `pcbc` mode over a concrete block algorithm.

## Risks
PCBC is niche and less widely exercised than CBC or CTR, so interoperability and testing coverage may be thinner. The implementation assumes full-block input and careful IV updates for both in-place and out-of-place cases, making alias handling a key correctness point. Any mistake in the propagate-on-both-sides rule causes decryption drift immediately after the first block.

## Test/build signals
The main build signal is successful template registration and namespace import from `CRYPTO_INTERNAL`. Runtime validation requires correct round-trip encryption/decryption on multi-block inputs, with special attention to in-place operation since it uses a different temporary-buffer path.
