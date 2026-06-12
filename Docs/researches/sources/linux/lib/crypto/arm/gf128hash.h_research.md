# Research: sources/linux/lib/crypto/arm/gf128hash.h

## Purpose
This header provides the ARM NEON GHASH acceleration hook for the GF(2^128) hash library. It dispatches GHASH block processing to a vmull.p8-based assembly routine when NEON is available and safe.

## Important APIs/data structures
It declares `pmull_ghash_update_p8(size_t blocks, struct polyval_elem *dg, const u8 *src, const struct polyval_elem *h)`. It defines a `have_neon` static key, `ghash_blocks_arch()`, and `gf128hash_mod_init_arch()`. The main data structures are `struct polyval_elem` and `struct ghash_key`.

## Control flow
`ghash_blocks_arch()` checks the NEON static key and `may_use_simd()`. When true, it processes at most `4096 / GHASH_BLOCK_SIZE` blocks per `scoped_ksimd()` section, calling `pmull_ghash_update_p8()` and advancing pointers until done. Otherwise it calls `ghash_blocks_generic()`. Initialization enables the static key when `HWCAP_NEON` is present.

## Dependencies
The file depends on ARM hardware capability detection, NEON/SIMD helpers, the generic GF128HASH implementation, and `ghash-neon-core.S`.

## Integration points
AES-GCM uses GHASH through this library, so this dispatch can accelerate `aesgcm.c`. The Makefile builds `arm/ghash-neon-core.o` under `CONFIG_CRYPTO_LIB_GF128HASH_ARCH`.

## Risks
The 4 KiB chunking bounds SIMD sections; changing it can affect scheduling latency. The assembly routine expects data and accumulator layout compatible with `struct polyval_elem`. The feature name is NEON, but the algorithm uses polynomial multiply over bytes via NEON instructions, so capability assumptions must remain valid for supported ARM targets.

## Test/build signals
Tests should compare GHASH generic and NEON outputs, including zero blocks, one block, many blocks, and AES-GCM vectors. Builds need ARM NEON and GF128HASH arch configuration.
