# Research: sources/gcc/libgfortran/generated/matmulavx128_i16.c

## Purpose
This generated file implements AVX128-specialized `MATMUL` support for `GFC_INTEGER_16` arrays inside libgfortran. It emits two target-specific entry points, `matmul_i16_avx128_fma3` and `matmul_i16_avx128_fma4`, which share the same control structure and differ only in the CPU target attribute and feature guard.

## Important APIs and Data Structures
- `gfc_array_i16`: the Fortran array descriptor type for 16-byte integer elements.
- `blas_call`: GEMM-style callback typedef specialized to `GFC_INTEGER_16` scalars and buffers.
- Descriptor/shape helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`.
- Runtime allocation and diagnostics: `xmallocarray`, `runtime_error`, `compile_options.bounds_check`.
- CPU-specialized export machinery: `internal_proto` and `__attribute__((__target__("avx,fma")))` or `__attribute__((__target__("avx,fma4")))`.
- Performance-kernel locals: packed panel `t1`, block sizes derived from `256` and `512`, and scalar accumulators `f11` through `f44` typed as `GFC_INTEGER_16`.

## Control Flow
The outer guard is `HAVE_GFC_INTEGER_16`. Inside it, the source emits one implementation for `HAVE_AVX && HAVE_FMA3 && HAVE_AVX128` and one for `HAVE_AVX && HAVE_FMA4 && HAVE_AVX128`.

Within either function, the flow is:
1. Assert that `a` or `b` has rank 2.
2. Allocate the destination descriptor if needed, inferring whether the result is vector-shaped or matrix-shaped from operand ranks.
3. If the destination already exists and bounds checking is enabled, verify its extents match the implied MATMUL result.
4. Derive output strides and normalize rank-1 results to use the same logical stride in both directions.
5. Interpret rank-1 `a` as a row matrix and rank-1 `b` as a column matrix, then compute `xcount`, `ycount`, and inner dimension `count`.
6. Reject inner-dimension mismatch with `runtime_error`.
7. Attempt a BLAS callback when contiguous-enough layout and the `blas_limit` threshold make offload worthwhile.
8. Otherwise, try the tuned blocked kernel when `rxstride == 1`, `axstride == 1`, `bxstride == 1`, and `b` is rank 2. This path zeroes the output, exits early on zero dimensions, packs tiles from `a` into `t1`, and updates the result with a 4x4 unrolled multiply-accumulate kernel plus cleanup loops.
9. Fall back to scalar loops in four layout-sensitive branches: contiguous inner loops, rank-1 `a`, accumulation order chosen by `axstride < aystride`, and a fully generic path.

## Dependencies
- Includes: `libgfortran.h`, `<string.h>`, `<assert.h>`.
- Standard heap management through `malloc` and `free`.
- Feature macros: `HAVE_GFC_INTEGER_16`, `HAVE_AVX`, `HAVE_FMA3`, `HAVE_FMA4`, `HAVE_AVX128`.
- Generator dependency signaled by the repeated comment that the tuned block was modified for `matmul.m4`.

## Integration Points
- Serves libgfortran’s MATMUL runtime for 128-bit integer elements using standard descriptor-based calling conventions.
- Accepts an optional BLAS callback from higher layers for large matrix products.
- Relies on runtime CPU-feature dispatch outside this file to select between FMA3 and FMA4 exports.
- Shares algorithmic structure with sibling generated MATMUL files for other scalar types, which keeps integration uniform across type-specialized dispatch tables.

## Risks
- The algorithm performs multiply-add accumulation in `GFC_INTEGER_16`; very large products or long reduction dimensions can overflow this type’s representable range.
- Generated duplication across FMA variants increases maintenance risk if only one copy is updated manually.
- Temporary-buffer allocation is not checked locally after `malloc`.
- The BLAS interface assumes a backend compatible with 16-byte integer operands; if such a callback is wired incorrectly, the offload path becomes a correctness hazard.
- Performance assumptions are strongly tied to stride layout; non-unit-stride cases skip the tuned kernel and may regress substantially.

## Test and Build Signals
- Build output is gated by `HAVE_GFC_INTEGER_16` plus AVX/FMA feature macros.
- Debug/assert-enabled builds verify the “at least one rank-2 input” precondition.
- `runtime_error` text gives explicit diagnostics for destination extent mismatch and incorrect `b` inner extent.
- Zero-length dimensions are treated as valid degenerate products and return after output initialization.
- The file contains no standalone tests, so the relevant signals are successful compilation of both target variants and libgfortran MATMUL regression coverage for integer-16 arrays.
