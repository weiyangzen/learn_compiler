# Research: sources/linux/crypto/khazad.c

## Purpose
- Implements the Khazad 64-bit block cipher as a generic kernel crypto algorithm.
- The file contains the full table-driven round function, key schedule, and algorithm registration for a fixed 128-bit-key cipher with eight rounds.

## Important APIs/Data Structures
- Key data is `struct khazad_ctx`, which stores separate encryption and decryption round-key arrays `E[]` and `D[]`, plus the large precomputed transformation tables `T0`..`T7` and round constants `c[]`.
- The externally relevant callbacks are `khazad_setkey()`, `khazad_encrypt()`, `khazad_decrypt()`, and the registered `struct crypto_alg khazad_alg` exposed as `khazad` / `khazad-generic`.

## Control Flow
- Setkey loads two 64-bit halves from the 16-byte input key, iteratively derives encryption round keys using table lookups and round constants, then constructs decryption round keys by transforming the reversed encryption schedule through `T7`-indexed S-box bytes.
- Encryption/decryption feed a single 64-bit block through the shared `khazad_crypt()` routine, which XORs the initial round key, applies seven full table-mix rounds, then a masked final round before writing the big-endian block back out.

## Dependencies
- Depends on `crypto/algapi.h`, unaligned big-endian load/store helpers, and the old `struct crypto_tfm` cipher API.
- The implementation is fully self-contained apart from registration helpers: there are no child algorithms or external tables beyond what is compiled into this file.

## Integration Points
- Integrates with the crypto core as a classic synchronous block cipher and can be wrapped by higher-level modes through the generic cipher allocator path.
- The module alias `khazad` is the discovery point for users that want this primitive, but all mode composition happens outside the file.

## Risks
- The table-driven implementation is dense and relies on fixed-width masking in the last round; small indexing or endian mistakes would invalidate every ciphertext while remaining hard to inspect manually.
- There are no inline key-length checks beyond the algorithm registration metadata, so the correctness of transform setup again depends on callers going through the crypto layer rather than invoking callbacks directly.

## Test/Build Signals
- Build/runtime signals are successful registration of `khazad-generic` with 8-byte blocks and 16-byte keys.
- There are no embedded self-tests or known-answer tests in the file; confidence comes from generic crypto selftest coverage for the registered cipher.
