# Research: sources/linux/crypto/rsassa-pkcs1.c

## Purpose
Implements the RSASSA-PKCS1-v1_5 signature scheme as a `crypto_sig` template layered over a child RSA `akcipher` transform. It handles EMSA-PKCS1-v1_5 encoding and decoding, maps hash algorithm names to ASN.1 DigestInfo prefixes, and exposes sign and verify operations in protocol-ready form.

## Important APIs/data structures
The file defines static `hash_prefix_*` byte arrays for MD5, SHA-1, RIPEMD-160, SHA-2, and SHA-3 variants, collected in `hash_prefixes[]`. `struct rsassa_pkcs1_ctx` stores the child RSA transform and key size, while `struct rsassa_pkcs1_inst_ctx` records the selected hash prefix for a template instance. Core routines are `rsassa_pkcs1_sign()`, `rsassa_pkcs1_verify()`, `rsassa_pkcs1_find_hash_prefix()`, and the key management and template creation helpers.

## Control flow
Template creation chooses a child RSA implementation and binds a specific hash prefix based on the algorithm name. Signing validates key presence, destination size, and digest length, constructs the EMSA block `0x01 || 0xff... || 0x00 || DigestInfo || digest`, then invokes the child private RSA operation by calling `crypto_akcipher_sync_decrypt()` on the encoded message representative. Verification checks sizes, performs the child public RSA operation asynchronously into a temporary buffer, and then parses the resulting EMSA encoding: optional leading zero handling, `0x01` prefix, `0xff` padding run, zero separator, expected hash prefix, and final digest comparison.

## Dependencies
Depends on the internal signature-template API, the raw RSA `akcipher` layer, hash algorithm naming conventions, scatterlist helpers, and crypto wait utilities for synchronous wrapping around async RSA operations.

## Integration points
This is the signature-oriented companion to `rsa-pkcs1pad.c`. Protocol code that already hashed a message can request an algorithm like `pkcs1pad(rsa,sha256)`-style signature support through the `crypto_sig` interface and let this template handle the DigestInfo and PKCS #1 v1.5 encoding details.

## Risks
The EMSA format is rigid, so digest-length and hash-prefix matching must remain exact. The file also supports a `none` hash prefix for legacy protocols, which broadens compatibility but can encourage unsafe usage if selected casually. Any discrepancy between the algorithm name and the DigestInfo prefix table would cause hard interoperability failures.

## Test/build signals
Build confidence comes from successful template registration and linkage against RSA, hash naming, and signature infrastructure. Runtime validation should include known-good sign/verify vectors for each supported digest family, correct handling of the `none` legacy case, and rejection of malformed padding, wrong digest lengths, or mismatched hash prefixes.
