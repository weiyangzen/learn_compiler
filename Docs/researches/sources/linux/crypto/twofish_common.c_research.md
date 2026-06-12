# Research: sources/linux/crypto/twofish_common.c

## Purpose
This file provides the shared key-schedule implementation for the Linux Twofish cipher implementation. It contains the precomputed permutation/MDS tables and the exported `__twofish_setkey()` / `twofish_setkey()` helpers that populate `struct twofish_ctx` for both generic-C and potential architecture-specific frontends.

## Important APIs/data structures
- `int __twofish_setkey(struct twofish_ctx *ctx, const u8 *key, unsigned int key_len)`: core key expansion routine.
- `int twofish_setkey(struct crypto_tfm *tfm, const u8 *key, unsigned int key_len)`: Crypto API wrapper around `crypto_tfm_ctx()`.
- `struct twofish_ctx` from `<crypto/twofish.h>`: receives whitening keys, round keys, and keyed S-box tables.
- Static tables `q0`, `q1`, and `mds[4][256]`: table-driven implementation of the Twofish permutations and MDS matrix.
- Macro families `CALC_S`, `CALC_SB_*`, and `CALC_K*`: generate RS-matrix derived S-vector bytes, keyed S-boxes, and whitening/round subkeys.

## Control flow
`__twofish_setkey()` first rejects unsupported key sizes that are not multiples of 8 bytes. It then derives the S-vector bytes from the user key using the RS matrix logic baked into `CALC_S`. The routine branches by key size: 128-bit uses the base `CALC_SB_2`/`CALC_K` path, 192-bit adds the third S word plus `CALC_SB192_2`/`CALC_K192`, and 256-bit adds the fourth S word plus `CALC_SB256_2`/`CALC_K256`. Each branch fills the keyed S-box tables for all 256 byte values and then computes 8 whitening subkeys plus 32 round subkeys. `twofish_setkey()` is a thin wrapper that forwards the transform context to `__twofish_setkey()`.

## Dependencies
- Linux Crypto API context handling via `<crypto/algapi.h>`.
- `struct twofish_ctx` definitions from `<crypto/twofish.h>`.
- Bit rotation helpers from `<linux/bitops.h>`.
- Standard kernel types and error codes.

## Integration points
- Exported with `EXPORT_SYMBOL_GPL`, so other Twofish frontends can reuse the same key schedule instead of duplicating it.
- Consumed directly by `sources/linux/crypto/twofish_generic.c`.
- Registers no algorithm itself; it is support code for cipher modules that expose Crypto API algorithms.

## Risks
- The implementation is macro-heavy and table-driven, which makes auditing and modification error-prone.
- Key-size handling only validates “multiple of 8 bytes”, so correctness depends on callers constraining sizes to the legal Twofish set through higher-level Crypto API metadata.
- Large static lookup tables improve speed at the cost of text/data footprint.

## Test/build signals
- Exports symbols and carries only module metadata, so build success depends on callers linking it into an actual cipher module.
- Returns `-EINVAL` for unsupported key length granularity, which is the main visible failure path in this file.
- The comments note unrolled key loops were deliberately avoided for code-size reasons, signaling a performance/size tradeoff already considered by maintainers.
