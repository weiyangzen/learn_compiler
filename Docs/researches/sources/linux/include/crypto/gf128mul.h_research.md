# Research: sources/linux/include/crypto/gf128mul.h

## Purpose
Declares GF(2^128) multiplication helpers and table structures for several byte/bit-endian representations.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_GF128MUL_H`. Important data structures/types include `gf128mul_64k`. Important callable APIs include `gf128mul_lle`, `gf128mul_mask_from_bit`, `gf128mul_x_lle`, `be64_to_cpu`, `gf128mul_x_bbe`, `gf128mul_x_ble`, `le64_to_cpu`, `gf128mul_x8_ble`, `gf128mul_init_64k_bbe`, `gf128mul_free_64k`, `gf128mul_64k_bbe`.

## Control Flow
Callers multiply 128-bit values by x or by another value using direct helpers or precomputed 4k/64k tables, depending on the representation required by a mode.

## Dependencies
Direct includes are `asm/byteorder.h`, `crypto/b128ops.h`, `linux/slab.h`.

## Integration Points
GCM, LRW, XTS, EME-like modes, and finite-field helper implementations.

## Risks
The header documents multiple incompatible element encodings. Mixing lle, bbe, and ble helpers silently produces wrong authentication tags or tweaks.

## Test/Build Signals
Mode known-answer tests and table allocation/free tests validate the contract.
