# Research: sources/gcc/libgfortran/generated/matmulavx128_r17.c

## Purpose
This generated libgfortran runtime unit implements the `MATMUL` intrinsic for `REAL(17)` arrays when the build targets the `-mprefer-avx128` code path. It provides AVX128-specialized entry points for rank-2 matrix multiplication and the rank-1 vector/matrix cases that Fortran permits.

## Important APIs/Data Structures
- `matmul_r17_avx128_fma3` and `matmul_r17_avx128_fma4`: exported internal entry points selected by target-feature attributes.
- `gfc_array_r17`: libgfortran descriptor carrying base address, rank, extents, and strides.
- `blas_call gemm`: front-end supplied BLAS callback used for large eligible multiplies.
- Descriptor helpers such as `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`, and `size0`.

## Control Flow
- Validates that at least one input is rank 2, then allocates/shapes `retarray` if needed.
- If bounds checking is enabled, verifies that an existing result descriptor matches the inferred output shape.
- Normalizes rank-1 operands into implicit row or column matrices, computes extents/strides, and rejects mismatched inner dimensions.
- If the operands are sufficiently contiguous and the operation size exceeds `blas_limit^3`, dispatches through `gemm` with transpose flags derived from stride layout and `try_blas` bits.
- Otherwise it selects among a tuned blocked kernel for fully contiguous data, stride-aware scalar loops for semi-contiguous layouts, and general fallback loops for arbitrary descriptor strides.

## Dependencies
- `libgfortran.h` for array descriptors, runtime helpers, and compile options.
- `<string.h>` and `<assert.h>`.
- `xmallocarray`, `runtime_error`, and plain `malloc`/`free` for the packed temporary buffer used by the blocked kernel.

## Integration Points
- Called by compiler-emitted libgfortran runtime glue for `MATMUL`.
- Cooperates with BLAS only when the front-end passes a non-null `gemm` pointer.
- Shares the generated algorithm template used by other real kinds, differing mainly in `GFC_REAL_17` typing and feature guards.

## Risks
- `REAL(17)` support is platform-specific; the file is entirely compiled out unless `HAVE_GFC_REAL_17` is defined.
- The BLAS path depends on compatible extended-precision support from the caller; that is typically less portable than `REAL(4)` or `REAL(8)`.
- The optimized blocked path allocates a temporary packing buffer and relies on stride/layout predicates being correct.
- Bounds validation only runs when `compile_options.bounds_check` is enabled.

## Test/Build Signals
- Build gating: `HAVE_GFC_REAL_17`, plus `HAVE_AVX`, `HAVE_AVX128`, and either `HAVE_FMA3` or `HAVE_FMA4` for the specialized entry points.
- The file is generated code with no local self-tests; confidence comes from libgfortran intrinsic regression coverage and successful target-feature compilation.
