# Research: sources/linux/drivers/crypto/ccp/ccp-crypto-rsa.c

## Purpose
This file implements CCP-backed RSA public and private operations for the Linux akcipher API. It parses ASN.1 RSA keys, stores modulus and exponent components in DMA-safe buffers, and submits RSA modular-exponentiation commands to the accelerator.

## Important APIs/Data Structures
- Request helpers: `akcipher_request_cast`, `ccp_rsa_complete`, `ccp_rsa_crypt`, `ccp_rsa_encrypt`, `ccp_rsa_decrypt`.
- Key management: `ccp_copy_and_save_keypart`, `ccp_check_key_length`, `ccp_rsa_free_key_bufs`, `ccp_rsa_setkey`, `ccp_rsa_setprivkey`, `ccp_rsa_setpubkey`.
- Transform lifecycle: `ccp_rsa_init_tfm`, `ccp_rsa_exit_tfm`, `ccp_rsa_maxsize`.
- Registration helpers: `struct ccp_rsa_def`, `ccp_register_rsa_alg`, `ccp_register_rsa_algs`.

## Control Flow
Key setup starts by clearing any existing key buffers, parsing a public or private RSA key with the generic kernel RSA parser, stripping leading zero bytes from modulus and exponent components, and saving them into freshly allocated sensitive buffers. It initializes SG entries for modulus, public exponent, and private exponent where present, derives `key_len` in bits from the modulus length, and rejects unsupported widths outside 8 to 4096 bits.

`ccp_rsa_crypt` fills a CCP RSA command with modulus size, exponent SG (public for encrypt, private for decrypt), modulus SG, source, source length, and destination SG, then submits through `ccp_crypto_enqueue_request`. On completion, `ccp_rsa_complete` sets `req->dst_len` to the modulus size in bytes.

## Dependencies
- Linux akcipher and internal RSA parsing APIs.
- CCP crypto queueing/context support from `ccp-crypto.h`.

## Integration Points
- Registered by `ccp-crypto-main.c` as the `rsa` akcipher implementation.
- Uses the generic CCP hardware queue, while actual command execution happens in `ccp-dev-v3.c` or `ccp-dev-v5.c`.
- Key-size limits interact with device generation via broader CCP capabilities, though this file itself caps at 4096 bits.

## Risks
- Leading-zero stripping changes stored lengths; any mismatch between parsed length and hardware expectations would break operation sizing.
- The code uses public/private exponent selection to map encrypt/decrypt semantics directly, so padding or higher-level RSA schemes are outside its scope.
- Sensitive key buffers must be freed through `kfree_sensitive`; leaks or alternate free paths would be problematic.

## Test/Build Signals
- Build signals: registers a single `rsa` akcipher algorithm with DMA-padded context.
- Runtime signals: key parsing failures and unsupported modulus widths surface during `set_{pub,priv}_key`.
- Validation should cover public encrypt, private decrypt, malformed keys, and destination-length reporting after completion.
