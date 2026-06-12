# Research: sources/linux/fs/crypto/hkdf.c

## Purpose
This file implements fscrypt's HKDF-SHA512 key derivation helper. It derives stable, domain-separated subkeys from fscrypt master keys or from software secrets derived by inline-encryption hardware for hardware-wrapped keys.

## Important APIs/Data Structures
- `HKDF_HASHLEN` fixes the HKDF digest length to `SHA512_DIGEST_SIZE`.
- `fscrypt_init_hkdf()` performs HKDF-Extract from master key bytes into a reusable `struct hmac_sha512_key`.
- `fscrypt_hkdf_expand()` performs HKDF-Expand using an fscrypt-specific info prefix and a one-byte context selector.
- The context values are declared in `fscrypt_private.h`, including contexts for key identifiers, per-file encryption keys, direct keys, IV_INO_LBLK keys, dirhash keys, and inode hash keys.

## Control Flow
`fscrypt_init_hkdf()` uses an all-zero SHA-512-length salt, computes HMAC-SHA512 over the provided master key, prepares the resulting PRK as an HMAC key, then wipes the temporary PRK.

`fscrypt_hkdf_expand()` iterates in SHA-512-sized blocks until the requested output length is filled. Each block HMAC includes the previous block if present, the fixed prefix `"fscrypt\0"`, the fscrypt context byte, caller-provided `info`, and the RFC 5869 counter. A partial final block is copied through a temporary buffer that is explicitly zeroed.

## Dependencies
The implementation depends on fscrypt private declarations and low-level HMAC-SHA512 helpers: `hmac_sha512_usingrawkey()`, `hmac_sha512_preparekey()`, `hmac_sha512_init()`, `hmac_sha512_update()`, and `hmac_sha512_final()`. It also depends on kernel zeroization helpers and warning macros.

## Integration Points
Keyring code initializes HKDF state when v2 raw keys or hardware-wrapped software secrets are added. Key setup code expands subkeys for per-file keys, per-mode direct keys, IV_INO_LBLK keys, dirhash SipHash keys, and inode hash keys. Policy/key identifier generation uses a distinct context for raw versus hardware-wrapped key identifiers.

## Risks
The critical risk is accidentally reusing HKDF info strings across semantic purposes. The fixed fscrypt prefix plus context byte is the local guard against cross-purpose key reuse. Callers must pass the correct context and info bytes, and must wipe derived raw key material after preparing transforms. The function only warns if `okmlen` exceeds the RFC 5869 maximum; callers should never depend on oversized output.

## Test/Build Signals
Build signals are availability of SHA-512 HMAC helpers and successful inclusion through `fscrypt_private.h`. Runtime validation should cover stable key identifiers, different outputs for different contexts, different outputs for different info strings, correct partial-output handling, and zeroization-sensitive paths in callers that derive temporary encryption keys.
