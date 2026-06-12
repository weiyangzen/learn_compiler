# Research: sources/gcc/libgfortran/generated/matmulavx128_r10.c

## Purpose
This generated libgfortran file implements AVX128-targeted `MATMUL` routines for `GFC_REAL_10` arrays. It provides `matmul_r10_avx128_fma3` and `matmul_r10_avx128_fma4`, which are structurally identical and differ in CPU-target feature selection.

## Important APIs and Data Structures
- `gfc_array_r10`: descriptor type for extended-precision real arrays represented as `GFC_REAL_10`.
- `blas_call`: GEMM callback signature specialized to `GFC_REAL_10`.
- Descriptor macros: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`.
- Runtime support functions and globals: `xmallocarray`, `runtime_error`, `compile_options.bounds_check`, `internal_proto`.
- Performance kernel state: packed scratch buffer `t1`, blocked loop indices, and scalar accumulators `f11` through `f44` typed as `GFC_REAL_10`.

## Control Flow
The source is emitted only under `HAVE_GFC_REAL_10`, then split into FMA3 and FMA4 variants behind AVX128-specific feature guards.

Each exported routine performs the following:
1. Assert that the MATMUL call shape is valid.
2. Allocate the result descriptor when needed, inferring vector or matrix shape from operand ranks.
3. If an existing destination is supplied and bounds checking is enabled, verify each relevant extent.
4. Normalize result strides and derive input strides and matrix dimensions.
5. Treat rank-1 operands as implicit row or column matrices and reject incompatible inner extents.
6. Attempt a BLAS callback when the size heuristic and stride conditions indicate it should be profitable.
7. If BLAS is not selected, use the tuned packed/blocking kernel for the contiguous matrix-matrix case with rank-2 `b`.
8. Otherwise, fall back to simpler scalar loop nests chosen by rank and stride layout.

The tuned kernel is the dominant specialized path: it zeroes `c`, exits for zero extents, allocates `t1`, packs `a` tiles, and computes 4x4 result tiles over blocked `j`, `l`, and `i` ranges. Cleanup loops cover remainders in each dimension.

## Dependencies
- Includes `libgfortran.h`, `<string.h>`, and `<assert.h>`.
- Uses standard `malloc` and `free`.
- Requires `HAVE_GFC_REAL_10`, `HAVE_AVX`, `HAVE_FMA3` or `HAVE_FMA4`, and `HAVE_AVX128`.
- The comments tie the optimized kernel back to translated BLAS-inspired code adapted by the MATMUL generator.

## Integration Points
- Integrates with libgfortran’s runtime MATMUL support for extended-precision real arrays.
- Can offload large products to a caller-provided GEMM implementation through the `blas_call` pointer.
- Uses standard Fortran array descriptors, so it participates in the same allocation, stride, and bounds-checking mechanisms as other libgfortran intrinsics.
- Exposes separate FMA3/FMA4 implementations for external CPU-feature dispatch.

## Risks
- `GFC_REAL_10` is an ABI-sensitive extended-precision type; correctness of the BLAS path depends on any supplied GEMM backend matching the exact calling and data representation expectations.
- Floating-point accumulation order differs between blocked and fallback paths, so numerical differences across layouts or dispatch choices are possible.
- `malloc` for the packed buffer is unchecked locally.
- The generated duplication across FMA variants and scalar-type siblings makes manual maintenance error-prone.
- Non-unit stride layouts miss the tuned kernel and may have much lower performance.

## Test and Build Signals
- The file contributes symbols only when the extended-real type and AVX128/FMA feature macros are enabled.
- Structural misuse is caught by `assert`; shape misuse is reported through `runtime_error`.
- Empty products are explicitly supported through early return after initialization.
- No standalone test logic is present, so the main signals are successful compilation of the targeted symbols and external MATMUL regression behavior for `REAL(10)` arrays.
