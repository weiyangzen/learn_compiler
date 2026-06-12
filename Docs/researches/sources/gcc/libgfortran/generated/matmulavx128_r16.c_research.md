# Research: sources/gcc/libgfortran/generated/matmulavx128_r16.c

## Purpose
This generated source provides AVX128-specialized implementations of the Fortran `MATMUL` intrinsic for `GFC_REAL_16` arrays. It exports `matmul_r16_avx128_fma3` and `matmul_r16_avx128_fma4`, allowing libgfortran to dispatch to CPU-targeted quadruple-precision real matrix multiplication code.

## Important APIs and Data Structures
- `gfc_array_r16`: Fortran descriptor type for 16-byte real arrays.
- `blas_call`: GEMM-style callback typedef specialized to `GFC_REAL_16`.
- Descriptor metadata APIs: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`.
- Runtime infrastructure: `xmallocarray`, `runtime_error`, `compile_options.bounds_check`, `internal_proto`.
- Tuned-kernel temporaries: `t1` packed panel buffer, block-size variables, and scalar accumulators `f11`..`f44` of type `GFC_REAL_16`.

## Control Flow
The source first checks `HAVE_GFC_REAL_16`. Within that scope it emits:
- `matmul_r16_avx128_fma3` under `HAVE_AVX && HAVE_FMA3 && HAVE_AVX128`
- `matmul_r16_avx128_fma4` under `HAVE_AVX && HAVE_FMA4 && HAVE_AVX128`

Both functions follow the same structure:
1. Assert that at least one operand is rank 2.
2. Allocate and shape the destination if it is unallocated.
3. Under `compile_options.bounds_check`, validate any pre-existing destination extents.
4. Derive output strides and logical matrix dimensions, including rank-1 reinterpretation for vectors.
5. Validate that the contraction dimension of `a` matches the leading dimension of `b`.
6. Attempt BLAS offload for favorable layouts above the cubic size threshold.
7. If BLAS is not taken, enter the tuned kernel when the result and both source inner layouts are unit-stride enough (`rxstride == 1`, `axstride == 1`, `bxstride == 1`, rank-2 `b`).
8. Otherwise, select among scalar fallback loop orders based on stride and operand rank.

The tuned kernel is a blocked implementation derived from a BLAS-like algorithm. It clears the output, handles empty products early, sizes and allocates `t1`, packs slices from `a`, updates 4x4 output fragments through `f11`..`f44`, and finishes with cleanup code for incomplete tiles.

## Dependencies
- Includes `libgfortran.h`, `<string.h>`, and `<assert.h>`.
- Uses `malloc`/`free` for the temporary packed panel.
- Depends on compile-time support for `GFC_REAL_16` plus AVX128 and either FMA3 or FMA4.
- The algorithmic body is generator-produced, as indicated by comments referencing `matmul.m4`.

## Integration Points
- Used by libgfortran’s internal MATMUL dispatch when quadruple-precision real arrays are involved.
- Interfaces with optional external GEMM backends through the `blas_call` callback for sufficiently large matrix products.
- Shares descriptor-based result allocation and bounds-checking behavior with the rest of the libgfortran runtime.
- The split between FMA3 and FMA4 variants fits a larger runtime CPU capability selection mechanism.

## Risks
- `GFC_REAL_16` support is platform- and ABI-sensitive; any BLAS backend or external caller must match the exact real-16 representation.
- Different execution paths can accumulate in different orders, so floating-point reproducibility may vary with stride layout or dispatch choice.
- The packed-buffer allocation is not checked for failure in the local code.
- The generated duplication across sibling files and FMA variants raises maintenance risk if fixes are not made at the template level.
- Optimization is highly layout-dependent, leaving strided or vector-shaped cases on slower fallback paths.

## Test and Build Signals
- The file only builds the specialized symbols when `HAVE_GFC_REAL_16` and the matching AVX128/FMA guards are enabled.
- Debug builds get the rank precondition through `assert`.
- Runtime dimension mismatches produce explicit `runtime_error` diagnostics.
- Zero-sized operations are intentionally handled without error.
- There are no local test hooks, so the main observable signals are successful compilation of the target-specific exports and broader libgfortran MATMUL regression coverage for `REAL(16)` arrays.
