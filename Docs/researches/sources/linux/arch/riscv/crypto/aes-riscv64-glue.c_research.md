# Research: sources/linux/arch/riscv/crypto/aes-riscv64-glue.c

## Purpose
This file is the Linux crypto API glue for the RISC-V vector-accelerated AES implementations. It registers the algorithms, performs feature gating, handles scatterlist walking, and falls back to generic key expansion where appropriate.

## Important APIs/data structures
Key entry points are `riscv64_aes_setkey()`, the per-mode skcipher handlers for ECB/CBC/CTS/CTR/XTS, and module init/exit. `struct riscv64_aes_xts_ctx` combines the normal AES context with a tweak-key encryption context. The file registers three base skcipher algorithms in `riscv64_zvkned_aes_skcipher_algs[]`, plus optional CTR and XTS skciphers with driver names `ctr-aes-riscv64-zvkned-zvkb` and `xts-aes-riscv64-zvkned-zvbb-zvkg`.

## Control flow
Each skcipher handler walks scatterlists with `skcipher_walk_virt()`, enters the kernel vector context, invokes the matching assembly routine, and advances the walk. CTS and XTS have split-path logic to keep the final full block and partial block together for ciphertext stealing. CTR additionally detects 32-bit counter overflow and splits the operation when the assembly helper cannot safely carry across the overflow. Module init probes ISA extensions and vector length, then registers only the algorithms the CPU can support.

## Dependencies
It depends on vector/SIMD kernel helpers, generic AES and XTS helpers, Linux skcipher internals, and assembly entry points from the sibling `.S` files. It also relies on runtime extension probes such as `riscv_isa_extension_available()` and `riscv_vector_vlen()`.

## Integration points
The Linux crypto API is the primary integration point: callers request `ecb(aes)`, `cbc(aes)`, `cts(cbc(aes))`, `ctr(aes)`, or `xts(aes)` and may receive these accelerated implementations. The file also binds to the assembly mode kernels by name.

## Risks
The most sensitive areas are scatterlist boundary handling, vector-context correctness, and CTR/XTS partial-tail handling. The code deliberately mixes generic key expansion with accelerated block processing, so any layout mismatch between C and assembly would cause silent crypto corruption.

## Test/build signals
Signals include successful registration only on capable CPUs, passing crypto self-tests for all five modes and all supported key sizes, and correct behavior on scatter-gather inputs with partial final blocks for CTS/CTR/XTS.
