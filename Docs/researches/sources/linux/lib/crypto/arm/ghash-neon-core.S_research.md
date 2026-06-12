# Research: sources/linux/lib/crypto/arm/ghash-neon-core.S

## Purpose
This ARM NEON assembly file implements GHASH update using `vmull.p8` polynomial multiplication. It accelerates GF(2^128) multiplication and reduction for GCM authentication.

## Important APIs/data structures
The exported function is `pmull_ghash_update_p8(size_t blocks, struct polyval_elem *dg, const u8 *src, const struct polyval_elem *h)`. NEON register aliases represent the hash key, accumulator, product limbs, temporary values, and pre-shifted key bytes. Macros include `__pmull_p8`, `__pmull_reduce_p8`, `vrev64_if_be`, and `ghash_update`.

## Control flow
The function loads the hash subkey, applies endian correction, precomputes shifted key variants, initializes reduction masks, and enters `ghash_update`. For each block, it loads input, byte-reverses as needed, XORs it into the accumulator, computes low, high, and Karatsuba middle products with `vmull.p8`, reduces the 256-bit product modulo the GHASH polynomial, and loops until all blocks are consumed. It stores the final accumulator back.

## Dependencies
It depends on `linux/linkage.h`, ARM assembler helpers, NEON support, endian configuration, and the data layout used by `struct polyval_elem`.

## Integration points
`arm/gf128hash.h` declares this function and calls it inside a `scoped_ksimd()` section. AES-GCM can benefit indirectly through GHASH.

## Risks
Endianness handling is crucial because GHASH uses a specific byte order. The polynomial multiplication macro is dense and adapted from a paper; register alias changes can easily introduce overlap bugs. The caller must guarantee SIMD safety.

## Test/build signals
Build requires NEON assembler support. Runtime tests should compare GHASH and AES-GCM tags against generic code for big- and little-endian builds, multiple block counts, and unaligned source data where supported.
