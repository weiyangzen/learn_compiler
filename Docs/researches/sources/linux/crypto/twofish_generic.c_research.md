# Research: sources/linux/crypto/twofish_generic.c

## Purpose
This file exposes the generic software Twofish block cipher implementation to the Linux Crypto API. It supplies single-block encrypt/decrypt routines and registers the `"twofish"` / `"twofish-generic"` cipher algorithm.

## Important APIs/data structures
- `static void twofish_encrypt(struct crypto_tfm *tfm, u8 *out, const u8 *in)`.
- `static void twofish_decrypt(struct crypto_tfm *tfm, u8 *out, const u8 *in)`.
- `static struct crypto_alg alg`: algorithm registration record with block size, key size limits, and callbacks.
- `struct twofish_ctx`: fetched with `crypto_tfm_ctx()`, supplies whitening keys `w`, round keys `k`, and keyed S-box tables `s`.
- Macro helpers `G1`, `G2`, `ENCROUND`, `DECROUND`, `ENCCYCLE`, `DECCYCLE`, `INPACK`, and `OUTUNPACK`.

## Control flow
`twofish_encrypt()` loads four 32-bit words from the input block, applies input whitening, executes eight Feistel cycles (16 rounds total) via the round macros, then writes the permuted/whitened result back to the output block. `twofish_decrypt()` mirrors that process with reversed round order and swapped whitening order. The module init path registers `alg` with `crypto_register_alg()`, and module exit unregisters it.

## Dependencies
- Depends on `twofish_setkey()` from the common Twofish code.
- Uses unaligned little-endian load/store helpers from `<linux/unaligned.h>`.
- Relies on Linux Crypto API cipher registration from `<crypto/algapi.h>`.

## Integration points
- Presents a `CRYPTO_ALG_TYPE_CIPHER` implementation named `"twofish"` with driver name `"twofish-generic"`.
- Meant to be selected by Crypto API users needing a synchronous block cipher backend.
- Uses the common key schedule file rather than owning key expansion itself.

## Risks
- Encrypt/decrypt logic is encoded almost entirely in macros, which obscures stepping and increases maintenance risk.
- The implementation is single-block only; higher-level modes must layer around it correctly.
- Any mismatch between `struct twofish_ctx` layout and macro expectations would be catastrophic, but that coupling is not locally asserted.

## Test/build signals
- Registers cleanly through standard `module_init`/`module_exit`.
- Build-time contract is visible in the algorithm metadata: block size `TF_BLOCK_SIZE`, key sizes `TF_MIN_KEY_SIZE` to `TF_MAX_KEY_SIZE`.
- No self-tests live in this file; correctness is expected to come from Crypto API test coverage and algorithm conformance tests elsewhere.
