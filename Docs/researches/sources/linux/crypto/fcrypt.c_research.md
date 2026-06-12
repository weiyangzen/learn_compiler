# Research: sources/linux/crypto/fcrypt.c

## Purpose
- Implements the legacy `fcrypt` block cipher as an 8-byte, 16-round Feistel network for the kernel crypto API.
- The file is self-contained: it hardcodes the four S-box tables, derives the per-round schedule from an 8-byte key, and registers a single generic cipher algorithm.

## Important APIs/Data Structures
- Core data is `struct fcrypt_ctx`, which stores 16 big-endian 32-bit round subkeys in `sched[]`, plus the `sbox0`..`sbox3` lookup tables and the `F_ENCRYPT` Feistel macro.
- Externally relevant entry points are `fcrypt_setkey()`, `fcrypt_encrypt()`, `fcrypt_decrypt()`, and the `struct crypto_alg fcrypt_alg` registration that exposes the algorithm as `fcrypt` / `fcrypt-generic`.

## Control Flow
- Module init registers `fcrypt_alg`; per-transform setup runs `fcrypt_setkey()`, which strips DES-style parity bits from the 8 key bytes, rotates the resulting 56-bit value by 11 bits between rounds, and fills `ctx->sched`.
- Encryption and decryption both copy an 8-byte block into two 32-bit halves, apply the Feistel round macro 16 times in forward or reverse schedule order, then copy the transformed block back to the caller buffer.

## Dependencies
- Depends on `crypto/algapi.h` for old-style `struct crypto_tfm` cipher registration and on kernel byte-order helpers from `<asm/byteorder.h>`.
- The key schedule has distinct 64-bit and 32-bit code paths selected by `BITS_PER_LONG`, so correctness depends on both implementations staying behaviorally identical.

## Integration Points
- Integrates with the generic cipher frontend through `crypto_register_alg()` and is discoverable via `MODULE_ALIAS_CRYPTO("fcrypt")`.
- Because the implementation exports only the generic kernel cipher callbacks, any higher-level mode using `crypto_alloc_cipher("fcrypt", ...)` will inherit this block primitive unchanged.

## Risks
- There is no explicit key-length validation in `fcrypt_setkey()` despite the algorithm definition fixing the key size at 8 bytes, so the caller contract relies on the crypto layer enforcing `.cia_min_keysize`/`.cia_max_keysize`.
- The implementation is intentionally legacy and table-driven; any endian or rotation bug would silently corrupt all ciphertext because there are no internal self-checks or test vectors in the file.

## Test/Build Signals
- Build confidence comes from successful registration as a `CRYPTO_ALG_TYPE_CIPHER` algorithm with fixed 8-byte block and key sizes.
- There are no embedded self-tests here, so runtime confidence comes from crypto selftest infrastructure or external users successfully allocating `fcrypt` and validating encrypt/decrypt round trips.
