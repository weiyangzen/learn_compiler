# Research: sources/linux/crypto/tea.c

## Purpose
`tea.c` implements and registers three related legacy block ciphers for the Linux crypto API: TEA, XTEA, and XETA. TEA is the original Tiny Encryption Algorithm, XTEA is the corrected extended variant, and XETA exists for compatibility with historically incorrect XTEA implementations.

## Important APIs And Data Structures
- Context types: `struct tea_ctx` and `struct xtea_ctx`, each holding four 32-bit key words.
- Key setup callbacks: `tea_setkey()` and `xtea_setkey()`.
- Block operations: `tea_encrypt()`, `tea_decrypt()`, `xtea_encrypt()`, `xtea_decrypt()`, `xeta_encrypt()`, `xeta_decrypt()`.
- Registration table: `tea_algs[3]`, a `struct crypto_alg` array publishing `tea`, `xtea`, and `xeta`.
- Module lifecycle: `tea_mod_init()` and `tea_mod_fini()`.

## Control Flow
All three algorithms use the legacy single-block `CRYPTO_ALG_TYPE_CIPHER` interface. The setkey functions simply load 16 input-key bytes into four little-endian 32-bit words stored in the transform context; unlike many newer algorithms, they do not validate `key_len` themselves and rely on the crypto core to enforce the fixed key-size contract advertised in `tea_algs[]`.

TEA encryption/decryption execute 32 rounds using the classic Feistel-like update with `TEA_DELTA`, while XTEA uses the corrected round-key selection order based on the evolving sum. XETA deliberately preserves the historically wrong order/parenthesization used by broken XTEA implementations so existing users can interoperate with that behavior.

Module init registers all three algorithms at once with `crypto_register_algs()`, and module exit unregisters them as a batch.

## Dependencies
- `crypto/algapi.h` and the generic crypto registration core.
- Unaligned little-endian load/store helpers.
- Kernel module/init infrastructure and basic types.

## Integration Points
- Callers can request `"tea"`, `"xtea"`, or `"xeta"` through the old cipher API, and higher-level mode wrappers can build ECB/CBC/CTR-style constructions on top of these block ciphers.
- `tcrypt.c` does not explicitly benchmark these names in the snippets reviewed here, but the algorithms remain available to generic crypto test infrastructure and external callers.

## Risks
- The setkey functions ignore the `key_len` argument entirely. That is acceptable only because the registered algorithm metadata constrains min/max key size to 16 bytes; misuse outside the normal crypto-core path would be unsafe.
- These are legacy ciphers and legacy API registrations. They are useful for compatibility, not for modern secure-design guidance.
- XETA intentionally encodes incorrect historical behavior, so consumers must understand that interoperability, not correctness relative to XTEA, is the goal.

## Test/Build Signals
- Build signals: batch registration should fully unwind on failure through `crypto_register_algs()`/`crypto_unregister_algs()`.
- Runtime coverage should include known-answer tests for TEA, XTEA, and XETA separately, since XETA is intentionally different rather than a synonym.
- Module aliases `tea`, `xtea`, and `xeta` are the discoverability signals exposed by the crypto registry.
