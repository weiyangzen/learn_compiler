# Research: sources/linux/lib/crypto/x86/ghash-pclmul.S

## Purpose
This assembly file implements PCLMULQDQ-accelerated GF(2^128) multiplication for POLYVAL and block processing for GHASH. It is the non-AVX PCLMUL backend used by `x86/gf128hash.h`.

## Important APIs/Data Structures
The local symbol `__clmul_gf128mul_ble` multiplies two 128-bit operands in XMM registers and reduces modulo the GHASH/POLYVAL field polynomial. Exported symbols are `polyval_mul_pclmul()` and `ghash_blocks_pclmul()`. `.Lbswap_mask` is used to byte-swap GHASH input blocks before mixing them into the accumulator.

## Control Flow
`__clmul_gf128mul_ble` computes carry-less partial products for low, high, and Karatsuba cross terms, combines them into a 256-bit product, then performs two reduction phases. `polyval_mul_pclmul()` loads operands, calls the helper, and stores the result. `ghash_blocks_pclmul()` loads the accumulator and key, then for each input block byte-swaps data, xors it into the accumulator, multiplies by the key helper, advances the data pointer, and finally stores the accumulator.

## Dependencies
The file depends on `<linux/linkage.h>`, `<asm/frame.h>`, SSE/XMM registers, `pclmulqdq`, and `pshufb`. It assumes callers have checked CPU feature availability and entered a usable kernel FPU context.

## Integration Points
The symbols are declared in `x86/gf128hash.h`. `polyval_mul_pclmul()` backs single POLYVAL/GHASH multiplication when AVX is unavailable, while `ghash_blocks_pclmul()` accelerates GHASH block accumulation for GCM-style consumers.

## Risks
Field element byte order is a common source of mistakes; GHASH uses `.Lbswap_mask` before accumulation while POLYVAL multiply consumes native little-endian element representation. Reduction constants and shifts are security-critical and must remain aligned with the field polynomial. The block loop assumes `nblocks > 0` when called.

## Test/Build Signals
Assembler success validates instruction support and frame annotations. GHASH/POLYVAL known-answer tests and GCM authentication tests should detect multiply, reduction, byte-order, and block-loop errors.
