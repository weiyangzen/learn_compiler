# Research: sources/linux/crypto/authencesn.c

## Purpose
Implements `authencesn`, an IPsec-oriented AEAD template derived from `authenc` that handles extended sequence numbers (ESN) by moving the high-order sequence bits between the associated-data prefix and a trailer position during MAC computation.

## Important APIs/Data Structures
- `crypto_authenc_esn_setkey()` / `crypto_authenc_esn_setauthsize()`.
- `crypto_authenc_esn_encrypt()` / `crypto_authenc_esn_decrypt()`.
- `crypto_authenc_esn_genicv()` and `crypto_authenc_esn_decrypt_tail()`.
- `struct authenc_esn_instance_ctx`, `struct crypto_authenc_esn_ctx`, `struct authenc_esn_request_ctx`.
- Reuses `crypto_authenc_extractkeys()` from `authenc.c`.

## Control Flow
Instance creation mirrors `authenc`: validate child ahash/skcipher choices, reject digest sizes between 1 and 3 bytes, synthesize names, and register an AEAD instance. Context init spawns live child tfms and sizes request storage based on the ahash digest size.

Encryption requires `assoclen >= 8` because ESN handling expects an 8-byte sequence field. `crypto_authenc_esn_encrypt()` skips AAD for payload encryption, optionally copies AAD to the destination, and encrypts the payload. MAC generation then temporarily rewrites the associated-data layout: it moves the high sequence word from bytes 4..7 to a trailer after the ciphertext, hashes the transformed view, and finally restores/copies the bytes and appends the tag.

Decryption performs the inverse transformation. It extracts the incoming tag, rewrites the source/destination scatterlist layout so the hash sees the ESN-expanded form, computes the hash, compares it, restores the associated-data prefix if needed, and decrypts only after authentication succeeds.

## Dependencies
- Same AEAD/ahash/skcipher template infrastructure as `authenc`.
- Scatterwalk helpers for byte relocation within scatterlists.

## Integration Points
- Registered as template `authencesn`.
- Tailored for IPsec ESN processing where associated data carries split sequence-number material.

## Risks
- Byte shuffling of the sequence-number high bits is subtle and easy to break when changing AAD layout assumptions.
- `assoclen < 8` is rejected; callers must know the exact wire-format contract.
- In-place and out-of-place decryption paths differ materially, so regressions can be path-specific.

## Test/Build Signals
- Module alias `authencesn`.
- No dedicated self-tests in this file; tag failures surface as `-EBADMSG`.
- Build-time dependency is the shared `crypto_authenc_extractkeys()` symbol.
