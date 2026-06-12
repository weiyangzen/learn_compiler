# Research: sources/linux/crypto/gcm.c

## Purpose
- Implements software Galois/Counter Mode and two protocol wrappers, RFC4106 and RFC4543, using the kernel AEAD template framework.
- The file builds higher-level AEAD instances on top of a CTR-mode skcipher or child GCM AEAD, while handling GHASH tag generation/verification, nonce layout, and scatterlist rewriting.

## Important APIs/Data Structures
- Key structures are `struct crypto_gcm_ctx`, `struct crypto_gcm_req_priv_ctx`, `struct crypto_rfc4106_ctx`, and `struct crypto_rfc4543_ctx`, each holding child transforms, nonce fragments, and request-private SG state.
- Important entry points include `crypto_gcm_setkey()`, `crypto_gcm_encrypt()/decrypt()`, the RFC4106/RFC4543 setkey/encrypt/decrypt wrappers, and the template registrations `gcm_base`, `gcm`, `rfc4106`, and `rfc4543`.

## Control Flow
- For plain GCM, `crypto_gcm_setkey()` programs the child CTR cipher and derives the GHASH subkey `H` by encrypting an all-zero block; each request then builds a synthetic SG that prepends an auth-tag buffer, hashes AAD and ciphertext with GHASH, runs CTR encryption/decryption, and appends or verifies the final tag.
- For RFC4106 and RFC4543, the wrapper transforms split trailing nonce material from the key, construct protocol-specific IV/AAD layouts in request-private buffers, then forward the request into an underlying child AEAD with adjusted `assoclen`, `cryptlen`, and SG wiring.

## Dependencies
- Depends on internal AEAD and skcipher template helpers, `crypto/gcm.h`, `crypto/gf128hash.h`, and scatterwalk APIs for in-place SG traversal and chaining.
- Template creation validates the spawned algorithms tightly: the GCM base requires `ctr(...)` with 16-byte IV and byte-sized block granularity, while RFC4106/RFC4543 require child AEADs with 12-byte IVs and stream-like blocksize 1.

## Integration Points
- Integrates with the kernel crypto template registry via `crypto_register_templates()`, letting other code instantiate `gcm(aes)`, `rfc4106(gcm(aes))`, or similar names through the generic allocator path.
- The RFC4106 and RFC4543 variants are protocol-facing integration points for IPsec-style packet layouts, where AAD slicing, nonce concatenation, and zero-length/plaintext-auth behavior must match the RFCs rather than raw GCM semantics.

## Risks
- Request setup is SG- and alignment-heavy; mistakes in forwarded offsets, authsize handling, or copied AAD lengths would produce authentication failures that are hard to diagnose because the child cipher still runs successfully.
- The software path computes tags synchronously around child-CTR execution, so any mismatch between tag placement and in-place versus out-of-place SG handling could corrupt buffers or verify against the wrong bytes.

## Test/Build Signals
- Build signals are successful registration of four crypto templates and successful compilation against the internal AEAD/skcipher APIs and GHASH helpers.
- Runtime confidence comes from crypto selftests elsewhere successfully instantiating and exercising `gcm`, `rfc4106`, and `rfc4543`; this file itself contains no standalone test vectors.
