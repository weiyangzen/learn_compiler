# Research: sources/linux/include/crypto/chacha20poly1305.h

## Purpose
Declares one-shot and scatterlist in-place ChaCha20-Poly1305 and XChaCha20-Poly1305 helpers.

## Important APIs/Data Structures
Important macros/constants include `__CHACHA20POLY1305_H`. Important data structures/types include `chacha20poly1305_lengths`. Important callable APIs include `chacha20poly1305_encrypt`, `xchacha20poly1305_encrypt`, `xchacha20poly1305_decrypt`, `chacha20poly1305_encrypt_sg_inplace`, `chacha20poly1305_decrypt_sg_inplace`.

## Control Flow
Encryption authenticates associated data and plaintext while appending a tag; decryption verifies the tag before accepting plaintext. Scatterlist helpers operate in place.

## Dependencies
Direct includes are `linux/types.h`, `linux/scatterlist.h`.

## Integration Points
Library users needing AEAD without the full crypto request API, including protocol code.

## Risks
Authentication failure must be honored. Nonce/key sizes and in-place scatterlist lengths must be exact.

## Test/Build Signals
Known-answer tests, bad-tag tests, and scatterlist boundary tests validate users.
