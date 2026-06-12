# Research: sources/gcc/libgfortran/generated/matmulavx128_i8.c

## Purpose
This generated source implements AVX128-optimized `MATMUL` routines for `GFC_INTEGER_8` arrays. It exports `matmul_i8_avx128_fma3` and `matmul_i8_avx128_fma4`, giving libgfortran two CPU-targeted versions of the same algorithm for 64-bit integer matrix multiplication.

## Important APIs and Data Structures
- `gfc_array_i8`: Fortran descriptor type for 8-byte integer arrays.
- `blas_call`: GEMM-like callback specialized to `GFC_INTEGER_8`.
- Descriptor helpers from `libgfortran.h`: rank, extent, stride, and dimension-setting macros.
- Runtime helpers: `xmallocarray`, `runtime_error`, `compile_options.bounds_check`, `internal_proto`.
- Algorithmic state: stride/dimension variables (`rxstride`, `rystride`, `axstride`, `aystride`, `bxstride`, `bystride`, `xcount`, `ycount`, `count`) plus packed buffer `t1` and scalar accumulators `f11`..`f44`.

## Control Flow
The file is wrapped in `#if defined(HAVE_GFC_INTEGER_8)`. Inside that guard, it emits one implementation for AVX128+FMA3 and another for AVX128+FMA4.

For each exported function:
1. Assert valid MATMUL shape assumptions.
2. Allocate and dimension the destination if it is not already allocated.
3. Under runtime bounds checking, verify the supplied destination shape.
4. Compute effective strides and logical matrix dimensions, including rank-1 normalization for vectors.
5. Validate that the reduction dimension from `a` matches the first dimension of `b`.
6. Attempt BLAS offload when `try_blas` is enabled, strides are compatible, and the cubic size heuristic exceeds `blas_limit`.
7. If BLAS is skipped, use the tuned blocked kernel in the contiguous rank-2 case. That kernel:
   - Clears the destination.
   - Returns immediately on zero dimensions.
   - Allocates a packed tile buffer limited to `65536` elements.
   - Packs slices of `a`.
   - Computes 4x4 output tiles across `512 x 256 x 256` blocking with scalar multiply-adds.
   - Executes cleanup loops for partial tiles.
8. Otherwise, use one of several scalar fallback loop nests selected by rank and stride layout.

## Dependencies
- Includes `libgfortran.h`, `<string.h>`, and `<assert.h>`.
- Uses `malloc` and `free` from the C runtime.
- Requires `HAVE_GFC_INTEGER_8` and the relevant AVX/FMA feature macros.
- The optimized kernel is described as generated from translated BLAS-style code and modified for `matmul.m4`.

## Integration Points
- Hooks into libgfortran’s MATMUL implementation for 64-bit integer element types.
- Accepts a caller-supplied GEMM callback for large matrix products, connecting this code to optional BLAS backends.
- Works directly over standard Fortran descriptors, including vector-matrix and matrix-vector cases handled through rank-1 descriptor interpretation.
- Exposes separate FMA3 and FMA4 symbols for outer runtime dispatch.

## Risks
- `GFC_INTEGER_8` accumulation still has finite range; long dot products can overflow even though the element type is wider than the smaller integer variants.
- The optimized kernel is only selected for favorable stride patterns, so descriptor layout can significantly change performance characteristics.
- The temporary packed buffer allocation is unchecked locally.
- Because the file is generated, manual edits are easy to lose or inconsistently apply across sibling files.
- Correctness of the BLAS path depends on consistent interpretation of transpose flags and leading dimensions derived from Fortran strides.

## Test and Build Signals
- Build activation depends on type support plus AVX128/FMA3 or AVX128/FMA4 feature macros.
- `assert` provides a debug-mode shape sanity check.
- `runtime_error` is used for destination bound mismatches and inner-dimension mismatches.
- Zero-dimension products are deliberately accepted and short-circuited.
- The source contains no self-testing harness, so external regression tests and successful code generation for both exported variants are the relevant signals.
