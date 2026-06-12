# Research: sources/linux/crypto/aria_generic.c

## Purpose
Implements the generic software backend for the ARIA block cipher, including key expansion, inverse round-key derivation, single-block encrypt/decrypt helpers, and Crypto API registration.

## Important APIs/data structures
- `struct aria_ctx` from `<crypto/aria.h>`: carries `enc_key`, `dec_key`, key length, and round count.
- `aria_set_encrypt_key()` / `aria_set_decrypt_key()`: derive round keys.
- `aria_set_key()`: validates key length and initializes the context.
- `__aria_crypt()`: common block transform used by both `aria_encrypt()` and `aria_decrypt()`.
- Exported helpers: `aria_set_key()`, `aria_encrypt()`, `aria_decrypt()`.
- `static struct crypto_alg aria_alg`: generic cipher registration.

## Control flow
- `aria_set_key()` accepts 16/24/32-byte keys, computes rounds, builds encrypt keys, then derives decrypt keys from them.
- `__aria_crypt()` reads a 16-byte block, applies the initial round key, alternates odd/even substitution-diffusion rounds, and finishes with the final keyed substitution step.
- The Crypto API wrappers `__aria_encrypt()` and `__aria_decrypt()` call `__aria_crypt()` with `enc_key` or `dec_key`.
- Module init and exit register and unregister `aria-generic`.

## Dependencies
- ARIA helper macros/tables from `<crypto/aria.h>`.
- Unaligned access helpers from `<linux/unaligned.h>`.
- The file is otherwise self-contained algorithm code.

## Integration points
- Registered as `aria` and `aria-generic` with `CRYPTO_ALG_TYPE_CIPHER`.
- Exported helpers let other kernel code reuse the implementation directly without going through the transform wrapper.

## Risks
- Key schedule and round functions are table-driven and dense; small arithmetic mistakes would silently corrupt outputs.
- The file only handles single-block operations through the legacy cipher API; higher-level modes depend on external wrappers.
- No file-local verification logic is present.

## Test/build signals
- Build signal: generic cipher module with `crypto_register_alg(&aria_alg)`.
- API signal: exports `aria_set_key`, `aria_encrypt`, and `aria_decrypt` for reuse.
- No local selftests are defined in the file.
