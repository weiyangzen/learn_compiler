# Research: sources/linux/drivers/crypto/padlock-aes.c

## Purpose
Implements VIA PadLock AES acceleration for x86 CPUs with the `XCRYPT` feature. It registers both the legacy single-block cipher API and skcipher ECB/CBC variants, wrapping the PadLock assembly instructions and CPU-specific workarounds.

## Important APIs/Data Structures
- `struct cword`: packed hardware control word describing rounds, mode, direction, and key size.
- `struct aes_ctx`: aligned encryption/decryption round keys, PadLock control words, and a `D` pointer selecting decrypt material.
- Key helpers:
  - `aes_set_key()`, `aes_set_key_skcipher()`
  - `padlock_reset_key()`, `padlock_store_cword()`
  - `rep_xcrypt_ecb()`, `rep_xcrypt_cbc()`, `padlock_xcrypt_ecb()`, `padlock_xcrypt_cbc()`
- Registered algorithms:
  - `aes_alg` (`CRYPTO_ALG_TYPE_CIPHER`)
  - `ecb_aes_alg`
  - `cbc_aes_alg`

## Control Flow
- Module init verifies the CPU feature flags and optionally enables prefetch workarounds for Nano stepping 2.
- `aes_set_key()` loads the raw key, prepares control words, and either:
  - lets hardware derive decryption keys for 128-bit AES;
  - or expands software round keys for other lengths.
- Encrypt/decrypt requests call the ECB/CBC handlers, which start a `skcipher_walk_virt()` loop and submit whole-block batches through the inline PadLock assembly helpers.
- Page-boundary-sensitive input is copied into aligned temporary stack buffers before issuing the `rep xcrypt*` instructions because PadLock may prefetch past the requested block.
- The per-CPU last-control-word cache is updated to avoid redundant reset sequences across requests.

## Dependencies
- Requires x86 PadLock CPU features and includes `<crypto/padlock.h>`.
- Uses generic AES key expansion for cases where hardware cannot derive decryption keys.
- Depends on FPU context rules noted in comments but does not explicitly manage FP state here.

## Integration Points
- Registers with the Linux crypto API under names `aes`, `ecb(aes)`, and `cbc(aes)` with PadLock-specific driver names.
- Uses `MODULE_DEVICE_TABLE(x86cpu, ...)` to bind module autoloading to CPU features rather than a platform device.

## Risks
- The implementation is highly architecture-specific and relies on exact alignment/stack assumptions around PadLock instruction prefetch behavior.
- Only 128-bit keys can use hardware key expansion; other sizes depend on software-expanded keys staying in the expected format.
- In-place control-word caching is per CPU, so unusual context-switch or hotplug edge cases need the invalidation done in `aes_set_key()`.

## Test/Build Signals
- Init path prints whether VIA PadLock ACE is being used and whether the Nano workaround is enabled.
- Registration failure paths cleanly unregister earlier algorithms, making module load/unload behavior a strong integration signal.
- Correct build requires x86-specific headers and PadLock instruction support.
