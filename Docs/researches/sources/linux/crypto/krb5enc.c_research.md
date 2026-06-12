# Research: sources/linux/crypto/krb5enc.c

## Purpose
Implements the `krb5enc` AEAD template, an RFC 3961-style Kerberos wrapper that combines a hash algorithm with a skcipher transform. It splits a packed key blob into integrity and encryption portions, hashes associated data plus plaintext or decrypted data, inserts or verifies the checksum, and delegates block encryption/decryption to a child skcipher.

## Important APIs/data structures
`struct krb5enc_instance_ctx` stores the ahash and skcipher spawns plus the per-request layout offset. `struct krb5enc_ctx` holds the instantiated child transforms. `struct krb5enc_request_ctx` contains forwarding scatterlists and a variable tail region that is reused for hash output and subordinate request objects. Key routines include `crypto_krb5enc_extractkeys()`, `krb5enc_setkey()`, `krb5enc_encrypt()`, `krb5enc_decrypt()`, and `krb5enc_create()`.

## Control flow
Template creation resolves child algorithms and sizes the shared request context so ahash and skcipher requests fit behind the wrapper-specific scratch area. `krb5enc_setkey()` parses the authenc-style key blob and programs both children. Encryption first digests associated data plus plaintext, writes the checksum into the destination tail, and then encrypts only the payload portion after skipping associated data via `scatterwalk_ffwd()`. Decryption runs the child cipher first, hashes the associated data plus recovered plaintext, copies the message checksum from the source tail, and rejects mismatches with `-EBADMSG` before completion.

## Dependencies
Relies on the internal AEAD, ahash, and skcipher template interfaces, `crypto/authenc.h` key-blob definitions, rtnetlink attribute parsing, and scatterwalk helpers. It also depends on child algorithms supplied at template instantiation time, so correctness is partly delegated to whatever hash and cipher implementations are bound underneath the wrapper.

## Integration points
This template is the glue between Kerberos profile code and generic Crypto API primitives. The Kerberos selftests use it to validate RFC 3961 style encrypt-then-checksum behavior, while the broader kernel can instantiate it through the crypto template mechanism with concrete hash and block cipher implementations.

## Risks
The request-context packing is delicate: `reqoff`, authsize, and subordinate request sizes must stay in sync with child algorithms or memory corruption becomes possible. The checksum is computed over decrypted data and compared with `crypto_memneq()`, so layout mistakes in associated-data length or checksum offset can produce silent interoperability failures. The template also assumes the authenc key encoding is correct and rejects malformed attributes aggressively.

## Test/build signals
Module registration through `crypto_register_template()` is the basic build-time signal that type metadata and instance creation compile cleanly. Runtime signals are successful `setkey`, encrypt, and decrypt operations with correct authsize handling, plus passing Kerberos selftests that exercise checksum insertion and verification paths.
