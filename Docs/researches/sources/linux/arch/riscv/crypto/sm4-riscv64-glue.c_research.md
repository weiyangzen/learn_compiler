# Research: sources/linux/arch/riscv/crypto/sm4-riscv64-glue.c

## Purpose
This file registers the RISC-V vector-accelerated SM4 cipher with the Linux crypto API and arbitrates between accelerated and generic implementations.

## Important APIs/data structures
Key functions are `riscv64_sm4_setkey()`, `riscv64_sm4_encrypt()`, `riscv64_sm4_decrypt()`, and the module init/exit pair. `riscv64_sm4_alg` is the registered `struct crypto_alg` with driver name `sm4-riscv64-zvksed-zvkb`.

## Control flow
Setkey uses the vector implementation only when `crypto_simd_usable()` is true; otherwise it falls back to generic `sm4_expandkey()`. Encrypt/decrypt do the same runtime choice between vectorized `sm4_crypt_zvksed_zvkb()` and generic `sm4_crypt_block()`. Module init probes for `ZVKSED`, `ZVKB`, and `vlen >= 128` before registering the algorithm.

## Dependencies
It depends on kernel vector/SIMD helpers, the generic SM4 library, and the assembly entry points defined in the sibling `.S` file.

## Integration points
The Linux crypto API consumes this as the `sm4` cipher implementation. The file also integrates with runtime ISA probing so the algorithm only registers on capable CPUs.

## Risks
The main risk is divergence between the accelerated and generic key schedule or block transform. Because the file falls back dynamically when SIMD is unusable, both paths must remain behaviorally identical.

## Test/build signals
Signals include successful conditional registration, passing SM4 test vectors on both accelerated and fallback paths, and stable operation in contexts where SIMD is unavailable.
