# Research: sources/linux/crypto/essiv.c

## Purpose
`essiv.c` implements the `essiv(cipher,hash)` crypto template for both skcipher and a narrow AEAD flavor. ESSIV derives a secondary IV-encryption key by hashing the main key, then encrypts the per-request IV before passing the request to the underlying block-encryption transform.

## Important APIs and Data Structures
`struct essiv_instance_ctx` stores the child spawn plus the parsed ESSIV cipher driver name and hash driver name.

`struct essiv_tfm_ctx` stores the child skcipher or AEAD tfm, the derived IV-encryption `crypto_cipher`, the `crypto_shash`, and AEAD IV-offset metadata.

`struct essiv_aead_request_ctx` stores temporary SG nodes, an optional copied associated-data buffer, and a nested AEAD request.

Core entry points are `essiv_skcipher_setkey()`, `essiv_aead_setkey()`, `essiv_skcipher_crypt()`, `essiv_aead_crypt()`, and `essiv_create()`.

## Control Flow
Template creation starts in `essiv_create()`. It parses the requested child algorithm and hash names, decides whether the child is an lskcipher or an AEAD, spawns the child, extracts the inner block cipher name from the child’s `cra_name`, looks up the hash algorithm, verifies that the ESSIV instantiation is supported, and registers either a skcipher or AEAD instance with inherited priority/alignment metadata.

Runtime key setup hashes the encryption key material into `salt`, then uses that digest as the key for the internal `essiv_cipher`. For skciphers the digest is over the raw key. For AEAD authenc cases the file extracts auth and enc subkeys from the authenc-packed key and hashes them in the expected order.

On each encrypt/decrypt request, the request IV is first encrypted with `essiv_cipher`. Skcipher requests then forward directly to the child skcipher. AEAD requests are more complex: the file may need to rewrite the AAD scatterlist because dm-crypt stores the sector number and ESSIV-derived IV in the associated-data region. In out-of-place encrypt cases it may allocate a temporary contiguous AAD copy, stitch together a replacement SG chain, and free that temporary buffer on completion.

## Dependencies
The file depends on internal skcipher, aead, hash, and authenc helpers, scatterwalk/SG chaining utilities, and crypto template registration.

It also depends on `internal.h` for crypto-core helpers and on the child algorithm naming convention being parseable by `parse_cipher_name()`.

## Integration Points
This template is explicitly designed around dm-crypt and fscrypt usage. The comments call out `essiv(cbc(aes),sha256)` as the common skcipher instantiation and `essiv(authenc(...),sha256)` as a dm-crypt-specific AEAD case.

The AEAD wrapper is intentionally tightly coupled to how dm-crypt embeds IV material into AAD; it is not a generic AEAD IV-transform abstraction.

## Risks
The file combines several fragile domains: template construction, key-derivation policy, nested requests, SG rewriting, and request-lifetime memory management.

`parse_cipher_name()` depends on simple parenthesis parsing of `cra_name`. Odd naming shapes in new child algorithms could break template creation.

AEAD handling is the highest-risk path because it rewrites associated-data layout and sometimes allocates a temporary AAD copy in atomic context. Any mismatch between dm-crypt expectations and this wrapper’s SG surgery would be hard to diagnose.

## Test/Build Signals
The module registers the `essiv` template and advertises `MODULE_ALIAS_CRYPTO("essiv")`.

Useful runtime signals are successful instantiation for `essiv(cbc(aes),sha256)` and supported authenc-based AEADs, correct rejection of unsupported hash/cipher combinations, and correct IV rewriting in both in-place and out-of-place request paths.
