# Research: sources/linux/crypto/ccm.c

## Purpose
Implements the CCM AEAD family for the Linux Crypto API, including the generic `ccm` template, lower-level `ccm_base`, RFC4309 IPsec variant, and a `cbcmac` helper template used to construct the MAC half.

## Important APIs/Data Structures
- AEAD context types: `struct crypto_ccm_ctx`, `struct crypto_rfc4309_ctx`, request-private `struct crypto_ccm_req_priv_ctx`.
- Formatting helpers `set_msg_len()`, `format_input()`, `format_adata()`.
- AEAD operations `crypto_ccm_encrypt()`, `crypto_ccm_decrypt()`, `crypto_ccm_auth()`.
- Template builders `crypto_ccm_create_common()`, `crypto_ccm_create()`, `crypto_ccm_base_create()`, `crypto_rfc4309_create()`, `cbcmac_create()`.

## Control Flow
CCM encryption first validates and rewrites the IV/counter block in `crypto_ccm_init_crypt()`, computes CBC-MAC input formatting in `crypto_ccm_auth()`, and then encrypts a synthetic scatterlist containing the authentication block plus payload through the child CTR skcipher. The encrypted first block provides the tag mask; the resulting authentication tag is copied to the tail of the destination.

Decryption mirrors the process: extract the incoming tag, decrypt the synthetic first block plus payload, recompute the MAC over the decrypted plaintext, and compare the recomputed tag against the decrypted/authenticated one. Any mismatch returns `-EBADMSG`.

Template creation enforces structural constraints: the MAC must be `cbcmac(...)` with a 16-byte digest, the cipher must be `ctr(...)` over a 16-byte-IV stream-style child, and both must wrap the same underlying block cipher. RFC4309 further repackages nonce/AAD layout for IPsec ESP and constrains authsize choices.

## Dependencies
- Crypto API AEAD, ahash, skcipher, shash, and cipher internals.
- Scatterlist walking/chaining helpers.
- `cbcmac` and CTR child algorithms.

## Integration Points
- Registers four templates: `cbcmac`, `ccm_base`, `ccm`, and `rfc4309`.
- Used by generic AEAD consumers and IPsec ESP with CCM.

## Risks
- CCM request construction mutates IV bytes in-place and builds synthetic scatterlists; callers and maintainers must preserve those layout assumptions.
- Tag verification depends on exact formatting of associated data length encodings and zero padding.
- RFC4309 path assumes specific AAD lengths (`16` or `20`) and 3-byte nonce derivation.

## Test/Build Signals
- Successful registration of all templates is the main build signal.
- Module aliases expose `ccm_base`, `ccm`, `rfc4309`, and `cbcmac`.
- No standalone self-test is embedded here.
