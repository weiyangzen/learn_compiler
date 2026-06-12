# Research: sources/linux/crypto/xts.c

## Purpose
This file implements the XTS block-cipher mode template for the Linux Crypto API, including ciphertext stealing support for non-block-multiple data lengths.

## Important APIs/data structures
- `struct xts_tfm_ctx`: holds the spawned data-path skcipher and tweak-path block cipher.
- `struct xts_request_ctx`: per-request tweak state, scatterlist tail handling, and embedded subrequest.
- `xts_setkey()`: splits the XTS key into data and tweak halves.
- `xts_encrypt()` / `xts_decrypt()`: top-level data paths.
- Helpers `xts_xor_tweak_*()`, `xts_cts_final()`, `xts_init_crypt()`, and `xts_create()`.

## Control flow
`xts_create()` validates that the wrapped algorithm is a 16-byte ECB-style cipher with no IV, normalizes names to `xts(<cipher>)`, and spawns both a skcipher instance for data encryption and a simple cipher for tweak generation. `xts_setkey()` verifies and splits the caller key, setting Key2 on the tweak cipher and Key1 on the data cipher. For a request, `xts_init_crypt()` rejects lengths below one block, computes the initial tweak by encrypting the IV, and prepares a subrequest over the block-aligned prefix. `xts_xor_tweak_pre()` XORs plaintext/ciphertext with successive GF(2^128) tweak values before the child cipher runs, and `xts_xor_tweak_post()` applies the second XOR pass afterward. If the length is not block aligned, `xts_cts_final()` performs ciphertext stealing on the final two blocks using an embedded subrequest and completion callback.

## Dependencies
- Crypto internals for skcipher/cipher spawning.
- XTS helpers from `<crypto/xts.h>`.
- GF(2^128) operations from `<crypto/gf128mul.h>` and `<crypto/b128ops.h>`.
- Scatterwalk helpers for ciphertext-stealing block manipulation.

## Integration points
- Registered as the `"xts"` Crypto API template with `MODULE_SOFTDEP("pre: ecb")`.
- Wraps ECB-like block ciphers and exposes standard skcipher semantics with 16-byte IVs.
- Relies on the DRM-style request callback path only indirectly through skcipher async completions.

## Risks
- Naming is brittle: the template expects or synthesizes an `ecb(<cipher>)` form and rejects backends that do not fit that convention.
- CTS handling is subtle and bifurcates behavior between encrypt and decrypt, especially around tweak advancement near the tail.
- XTS is invalid for data shorter than one block, and the code enforces that with `-EINVAL`.

## Test/build signals
- Creation-time validation covers block size, IV shape, key-size doubling, and cipher naming.
- The request context size is explicitly extended to include child request storage.
- Standard module registration plus internal namespace import indicate this is an in-tree template implementation rather than a standalone cipher.
