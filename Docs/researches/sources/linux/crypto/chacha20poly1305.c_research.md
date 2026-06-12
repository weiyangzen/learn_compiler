# Research: sources/linux/crypto/chacha20poly1305.c

## Purpose
Implements RFC7539-style ChaCha20-Poly1305 AEAD templates by composing a ChaCha-family skcipher child with the generic Poly1305 implementation and handling both standard 96-bit nonce and ESP-style 64-bit nonce forms.

## Important APIs/Data Structures
- `struct chachapoly_ctx`: child skcipher plus fixed salt suffix.
- `struct chachapoly_req_ctx`: per-request tag buffers, lengths, flags, and embedded `struct chacha_req`.
- Pipeline helpers `chacha_iv()`, `poly_genkey()`, `poly_hash()`, `poly_verify_tag()`.
- AEAD entry points `chachapoly_encrypt()`, `chachapoly_decrypt()`.
- Template creation `chachapoly_create()`, `rfc7539_create()`, `rfc7539esp_create()`.

## Control Flow
The implementation uses an explicit staged pipeline. For encryption, `chacha_encrypt()` encrypts the payload with block counter 1, then `poly_genkey()` derives the one-time Poly1305 key by running ChaCha with counter 0 over 32 zero bytes, and `poly_hash()` authenticates AAD, padding, ciphertext, padding, and the final length block before appending the tag.

Decryption reverses the order: derive the Poly1305 key, hash and verify the AAD/ciphertext/tag, then decrypt the ciphertext, and finally re-check the copied tag via `poly_verify_tag()`. `async_done_continue()` centralizes callback chaining and strips `CRYPTO_TFM_REQ_MAY_SLEEP` after entering async completion context.

Template creation requires the second argument to name `poly1305`/`poly1305-generic`, validates that the chosen child is a 16-byte-IV stream cipher with block size 1, and supports two public templates: `rfc7539` with 12-byte IV and `rfc7539esp` with 8-byte IV plus embedded salt.

## Dependencies
- Crypto API AEAD and skcipher internals.
- Poly1305 library and scatterwalk utilities.
- ChaCha child algorithm registered elsewhere.

## Integration Points
- Registers templates `rfc7539` and `rfc7539esp`.
- Consumes a ChaCha-family skcipher child and generic Poly1305 hash implementation.

## Risks
- The staged async pipeline is subtle; callback ordering bugs would break authentication or completion semantics.
- Tag verification happens after decrypt in the async decrypt callback chain but only after Poly1305 input has been computed from ciphertext; that split is correct but maintenance-sensitive.
- Key material and tag buffers live in request context, so reqsize/alignment must stay consistent with embedded request structures.

## Test/Build Signals
- Module aliases `rfc7539` and `rfc7539esp`.
- No local self-tests; correctness depends on Crypto API tests and protocol consumers.
