# Research: sources/linux/crypto/sm4_generic.c

## Purpose
`sm4_generic.c` registers a generic SM4 block cipher implementation with the Linux crypto API’s legacy `CRYPTO_ALG_TYPE_CIPHER` interface. It is the adapter layer between the reusable SM4 library code and the generic crypto algorithm registry.

## Important APIs And Data Structures
- Cipher callbacks: `sm4_setkey()`, `sm4_encrypt()`, `sm4_decrypt()`.
- `sm4_alg`: the `struct crypto_alg` describing the exported cipher under names `sm4` and `sm4-generic`.
- Module lifecycle hooks: `sm4_init()` and `sm4_fini()`.
- `struct sm4_ctx`: transform-private key schedule storage obtained via `crypto_tfm_ctx(tfm)`.

## Control Flow
Key setup uses `sm4_setkey()`, which retrieves the transform-private `struct sm4_ctx` and delegates all key expansion and validation to `sm4_expandkey()`. Block encryption and decryption are thin wrappers over `sm4_crypt_block()`, selecting either the forward or reverse round-key schedule from the transform context.

Module initialization registers `sm4_alg` with `crypto_register_alg()`. The algorithm advertises fixed 16-byte key sizes, 16-byte block size, and the generic driver name `sm4-generic`. Module exit simply unregisters the same algorithm.

## Dependencies
- `crypto/sm4.h` for the SM4 context and library entry points.
- `crypto/algapi.h` and the generic crypto core for the legacy cipher registration path.
- Kernel init/module infrastructure and unaligned helpers.

## Integration Points
- Callers requesting `"sm4"` or `"sm4-generic"` through the old cipher API can receive this implementation.
- Higher-level skcipher modes such as ECB/CBC/CTR/CTS/XTS over SM4 depend on a block-cipher provider like this one.
- This file depends on `sm4.c` for the actual algorithmic work; it does not implement SM4 rounds itself.

## Risks
- This file uses the older `crypto_alg` cipher interface rather than the newer `skcipher` frontend, so wrappers and modes must adapt it appropriately elsewhere.
- Key validation is delegated entirely to `sm4_expandkey()`. Any library regression there immediately affects registration users here.
- Because the algorithm is fixed-key-size and single-block oriented, callers expecting mode handling or IV support from this layer would misuse the interface.

## Test/Build Signals
- Build signals: successful linking requires the SM4 library symbols.
- Runtime coverage should include algorithm registration, setkey failure on non-16-byte keys, and known-answer block encrypt/decrypt tests.
- Module aliases `sm4` and `sm4-generic` are the discovery hooks visible to userspace and in-kernel consumers.
