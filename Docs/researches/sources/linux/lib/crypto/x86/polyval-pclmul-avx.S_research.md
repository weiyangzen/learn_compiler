# Research: sources/linux/lib/crypto/x86/polyval-pclmul-avx.S

## Purpose
This file implements accelerated POLYVAL multiplication and block evaluation using PCLMULQDQ with AVX-encoded SIMD instructions. It batches eight 16-byte blocks per stride to amortize finite-field reduction.

## Important APIs/Data Structures
The exported symbols are `polyval_mul_pclmul_avx(struct polyval_elem *a, const struct polyval_elem *b)` and `polyval_blocks_pclmul_avx(struct polyval_elem *acc, const struct polyval_key *key, const u8 *data, size_t nblocks)`. `STRIDE_BLOCKS` is 8. The block routine expects precomputed key powers ordered as `h^8` through `h^1`. XMM registers hold the accumulator, partial polynomial products (`LO`, `MI`, `HI`), folded product halves (`PL`, `PH`), and the reduction constant `GSTAR`.

## Control Flow
`polyval_mul_pclmul_avx` loads one accumulator and one key element, performs schoolbook 128x128 polynomial multiplication, reduces the 256-bit result modulo the POLYVAL field polynomial, and stores the result. `polyval_blocks_pclmul_avx` loads the accumulator, consumes full eight-block strides with `full_stride`, reduces between strides, then handles a 1-7 block tail with `partial_stride`. The reduction is Montgomery-style and folds low product bits using the `g*(x)` constant.

## Dependencies
The file depends on `<linux/linkage.h>` and `<asm/frame.h>` for symbol and frame macros. It requires PCLMULQDQ and AVX instruction encoding; runtime dispatch and FPU ownership must be handled by the caller. The field polynomial and Montgomery representation must match the generic POLYVAL implementation and key precomputation layout.

## Integration Points
These symbols are consumed by the x86 POLYVAL implementation and likely selected when PCLMUL/AVX are available. The block API updates the accumulator in place, so it integrates directly with higher-level GHASH/POLYVAL-style streaming code that has already handled buffering and key setup.

## Risks
The stride algorithm relies on exact ordering of key powers; reversing the order silently computes the wrong polynomial. Tail handling adjusts the key pointer based on remaining blocks and is sensitive to off-by-one errors. Because the code uses unaligned loads and in-place accumulator stores, callers must provide valid complete blocks and ensure the FPU/SIMD context is available.

## Test/Build Signals
Build signals are clean assembly and exported symbols. Test signals include POLYVAL known-answer tests, random comparisons against the generic implementation for every block count from 1 through several strides, and targeted tail tests for 1, 2, 3, 4, 5, 6, and 7 remaining blocks.
