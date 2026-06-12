# Research: sources/linux/crypto/xcbc.c

## Purpose
This file implements the XCBC-MAC template in the Linux Crypto API. Rather than providing a standalone primitive, it wraps an underlying 128-bit block cipher into a keyed hash (`shash`) algorithm named `"xcbc"`.

## Important APIs/data structures
- `struct xcbc_tfm_ctx`: owns the spawned child cipher and two derived subkey blocks stored in flexible-array `consts`.
- `crypto_xcbc_digest_setkey()`: derives XCBC subkeys K1/K2/K3 from the user key using the child cipher.
- `crypto_xcbc_digest_init()`, `crypto_xcbc_digest_update()`, `crypto_xcbc_digest_finup()`: shash data path.
- `xcbc_create()`: template instantiation function.
- `static struct crypto_template crypto_xcbc_tmpl`.

## Control flow
At template instantiation, `xcbc_create()` validates that the requested child is a block cipher with 16-byte blocks, grabs a cipher spawn, and registers a shash instance whose context size includes space for two subkey blocks. On `setkey`, the code keys the child cipher with the caller’s key, encrypts three fixed constant blocks (`0x01`, `0x02`, `0x03` repeated) to derive subkeys, then rekeys the child with K1. `update()` processes all whole blocks in CBC-MAC style by XORing the running state with input and encrypting in place. `finup()` handles the last block: if the tail is partial, it applies ISO/IEC 9797-style `0x80` padding and XORs K3; otherwise it XORs K2, then encrypts once more to produce the MAC. Module init/exit register and unregister the `"xcbc"` template.

## Dependencies
- Crypto template/spawn helpers from `<crypto/internal/cipher.h>` and `<crypto/internal/hash.h>`.
- XOR helpers from `<crypto/utils.h>`.
- Dynamic allocation with `kzalloc`.

## Integration points
- Consumed as a Crypto API template, e.g. higher layers instantiate `xcbc(<cipher>)`.
- Uses `crypto_grab_cipher()` / `crypto_spawn_cipher()` to wrap an existing block cipher implementation.
- Advertises internal-namespace dependency with `MODULE_IMPORT_NS("CRYPTO_INTERNAL")`.

## Risks
- Only 16-byte block ciphers are supported; misuse with other block sizes is rejected at creation time.
- `update()` assumes callers hand it full blocks except for the final `finup()` segment, matching the flags `CRYPTO_AHASH_ALG_BLOCK_ONLY` and `CRYPTO_AHASH_ALG_FINAL_NONZERO`.
- Security depends on correct two-step rekeying: first with the user key to derive subkeys, then with K1 for actual MAC processing.

## Test/build signals
- Strong build-time shape checks are encoded through template creation validation and shash flags.
- Errors propagate from child cipher keying and instantiation, so registration success does not guarantee runtime usability with every requested backend.
- The file is self-contained as a template module and should build cleanly whenever Crypto internal interfaces are enabled.
