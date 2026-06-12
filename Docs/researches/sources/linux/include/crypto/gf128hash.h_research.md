# Research: sources/linux/include/crypto/gf128hash.h

## Purpose
Declares GHASH and POLYVAL finite-field key/context types and streaming helpers.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_GF128HASH_H`, `POLYVAL_BLOCK_SIZE`, `POLYVAL_DIGEST_SIZE`. Important data structures/types include `polyval_elem`, `ghash_key`, `polyval_key`, `ghash_ctx`, `polyval_ctx`. Important callable APIs include `ghash_preparekey`, `polyval_preparekey`, `ghash_init`, `polyval_init`, `polyval_export_blkaligned`, `ghash_update`, `polyval_update`, `ghash_final`, `polyval_final`, `ghash`, `polyval`.

## Control Flow
Users prepare a raw field key, initialize a GHASH or POLYVAL context, update with blocks or partial data, and export/finalize the accumulator. Some platforms precompute powers or architecture-specific key formats.

## Dependencies
Direct includes are `crypto/ghash.h`, `linux/string.h`, `linux/types.h`. Configuration-sensitive paths mention `CONFIG_CRYPTO_LIB_GF128HASH_ARCH`, `CONFIG_PPC64`, `CONFIG_RISCV`, `CONFIG_S390`, `CONFIG_ARM64`, `CONFIG_X86`.

## Integration Points
AES-GCM, POLYVAL/GCM-SIV-style code, and architecture accelerated GF(2^128) implementations.

## Risks
Representation conversion between GHASH and POLYVAL is easy to get wrong; key lifetime is held by pointer in contexts.

## Test/Build Signals
GHASH/POLYVAL known-answer tests and accelerated/fallback comparisons validate behavior.
