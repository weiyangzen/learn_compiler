# Research: sources/linux/crypto/des_generic.c

## Purpose
`des_generic.c` registers the generic DES and Triple-DES EDE block cipher implementations with the kernel crypto API.

## Important APIs and Data Structures
The file defines two `struct crypto_alg` entries in `des_algs[]`: one for `des` and one for `des3_ede`.

Key setup is handled by `des_setkey()` and `des3_ede_setkey()`, which delegate to `des_expand_key()` and `des3_ede_expand_key()`.

Block transforms are thin wrappers: `crypto_des_encrypt()`, `crypto_des_decrypt()`, `crypto_des3_ede_encrypt()`, and `crypto_des3_ede_decrypt()`.

## Control Flow
At key setup time, the relevant expand-key helper validates and expands the raw key into the algorithm context (`struct des_ctx` or `struct des3_ede_ctx`). If the helper returns `-ENOKEY` for a weak key, the wrapper either converts that to `-EINVAL` when `CRYPTO_TFM_REQ_FORBID_WEAK_KEYS` is set or accepts it otherwise. Any real failure zeroes the context.

Encrypt/decrypt operations simply retrieve the expanded context from `crypto_tfm_ctx()` and invoke the lower-level DES routines.

Module init registers both algorithms at once with `crypto_register_algs()`, and exit unregisters them together.

## Dependencies
The implementation relies on `<crypto/internal/des.h>` for key expansion and round functions, plus the classic synchronous cipher API from `algapi`.

## Integration Points
These algorithms serve as baseline software implementations. Higher-level modes like CBC, ECB, CTR, CTS, and template wrappers can compose over them through the crypto API.

Because the driver names are `des-generic` and `des3_ede-generic`, they also act as fallback implementations when no architecture-specific accelerator has higher priority.

## Risks
DES is legacy cryptography with known security limitations; this file deliberately exposes it for compatibility, not modern security.

Weak-key handling is subtle: callers must set `CRYPTO_TFM_REQ_FORBID_WEAK_KEYS` if they want weak DES keys rejected instead of accepted.

The file is intentionally thin. Any correctness issue in key expansion or block rounds lives in the shared DES internals rather than here.

## Test/Build Signals
Registration of both entries in `des_algs[]` is the main build/runtime signal. Module aliases cover `des`, `des-generic`, `des3_ede`, and `des3_ede-generic`.

Useful runtime checks are key setup behavior with weak keys and successful one-block encrypt/decrypt through the synchronous cipher API.
