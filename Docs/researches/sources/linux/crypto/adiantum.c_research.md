# Research: sources/linux/crypto/adiantum.c

## Purpose
This file implements the Adiantum length-preserving encryption mode as a crypto template. It composes an XChaCha stream cipher, a 128-bit block cipher, and an NH+Poly1305 hash construction into a tweakable skcipher intended for disk-sector style data on CPUs without strong native crypto acceleration.

## Important APIs / Data Structures
- `struct adiantum_instance_ctx` holds spawns for the inner stream cipher and block cipher.
- `struct adiantum_tfm_ctx` stores live child transforms plus derived subkeys for Poly1305/NH.
- `struct nhpoly1305_ctx` carries incremental NH and Poly1305 hashing state for the bulk-message hash.
- `adiantum_setkey()` derives `K_E` and `K_H` from the caller-provided XChaCha key by encrypting a zero buffer under a fixed IV.
- `adiantum_crypt()` is the core encrypt/decrypt engine shared by `adiantum_encrypt()` and `adiantum_decrypt()`.
- `adiantum_create()` is the template constructor that validates and instantiates `adiantum(streamcipher,blockcipher)`.

## Control Flow
- Template instantiation begins in `adiantum_create()`: it validates type compatibility, grabs the stream-cipher and block-cipher spawns, rejects the deprecated third parameter, checks the inner algorithm set, fills the instance metadata, and registers the resulting skcipher instance.
- Transform setup in `adiantum_init_tfm()` spawns concrete child transforms and sizes the request context so it can hold either hashing state or a nested skcipher request.
- `adiantum_setkey()` first sets the stream cipher key, then uses that stream cipher to derive the block-cipher key plus hash subkeys, and finally programs the block cipher and in-memory hash state.
- The actual operation in `adiantum_crypt()` performs the Adiantum two-hash/two-middle-step construction:
  - Hash `(bulk length, tweak)` with Poly1305.
  - Hash the bulk message with NH+Poly1305.
  - Combine the rightmost 16-byte block with those hashes.
  - Encrypt or decrypt that 16-byte block with the block cipher.
  - Use the middle block as the XChaCha IV prefix and stream-encrypt the bulk.
  - Recompute the second hash step over the destination bulk and write the final rightmost block.
- Fast paths exist for single-page SG segments; general SG handling falls back to scatterwalk and SG copy helpers.

## Dependencies
- Uses internal cipher, skcipher, and Poly1305 headers plus the NH hash interface.
- Depends on `scatterwalk` and SG copy helpers for handling bulk data in scatterlists.
- Uses template/spawn machinery from the crypto core via `crypto_check_attr_type()`, `crypto_grab_skcipher()`, `crypto_grab_cipher()`, and `skcipher_register_instance()`.

## Integration Points
- Registers a `crypto_template` named `adiantum`, so users instantiate variants such as `adiantum(xchacha12,aes)`.
- Integrates with the generic template manager and type registration in `algapi.c`/`algboss.c`.
- Depends on stream cipher names `xchacha12` or `xchacha20`, and on any 128-bit-block cipher with a 256-bit key window.
- Exposes its implementation as a skcipher, making it usable by consumers such as storage encryption code.

## Risks
- Key derivation is all-or-nothing: stream-cipher key setup, derived block-cipher key setup, and in-memory subkey extraction must all succeed consistently.
- The algorithm is length-preserving but assumes messages are at least one 16-byte right-hand block; shorter requests are rejected.
- Scatterlist fast paths optimize for single-page layouts; callers with fragmented buffers take the slower path and depend on correct SG copying.
- The template deliberately rejects unsupported inner algorithms; configuration or module load issues can surface as instantiation failures rather than runtime fallback.

## Test / Build Signals
- Built when `CONFIG_CRYPTO_ADIANTUM` is enabled.
- Registers via `module_init()`/`module_exit()` as a crypto template, not as a direct algorithm object.
- `MODULE_ALIAS_CRYPTO("adiantum")` is the load signal for template-based lookup.
- The code’s explicit support checks for XChaCha12/XChaCha20 and 128-bit block ciphers are the key compatibility signals for integration testing.
