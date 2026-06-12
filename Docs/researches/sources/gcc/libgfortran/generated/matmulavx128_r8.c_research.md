# Research: sources/gcc/libgfortran/generated/matmulavx128_r8.c

## Purpose
This generated runtime source implements Fortran `MATMUL` for `REAL(8)` arrays on the AVX128 path in libgfortran. It handles full matrix multiplication plus the mixed rank-1 cases and chooses between BLAS, a tuned blocked kernel, and scalar fallbacks.

## Important APIs/Data Structures
- `matmul_r8_avx128_fma3` and `matmul_r8_avx128_fma4`.
- `gfc_array_r8` descriptors for the result and operand arrays.
- `blas_call gemm`, acting as a `dgemm`-style callback.
- Core descriptor macros and helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`, `size0`.

## Control Flow
- Validates operand ranks, then infers or checks the result descriptor shape.
- Normalizes rank-1 operands into implicit matrices and computes `xcount`, `ycount`, `count`, and the working strides.
- Rejects inner-dimension mismatches with `runtime_error`.
- Dispatches to the BLAS callback when the result is contiguous enough and the problem volume crosses the cubic `blas_limit` threshold.
- If BLAS is not used, executes either the contiguous blocked kernel with scratch packing, a semi-contiguous direct loop, or the fully general stride-aware triple loop.

## Dependencies
- `libgfortran.h`, `<string.h>`, `<assert.h>`.
- Runtime allocation and diagnostic helpers such as `xmallocarray` and `runtime_error`.
- `malloc`/`free` for the blocked-kernel scratch area.

## Integration Points
- Consumed by compiler-generated libgfortran call sites for `REAL(8)` `MATMUL`.
- Relies on the front-end to optionally pass a BLAS routine pointer and flags describing conjugation/transpose behavior.
- Must stay behaviorally aligned with the other generated real-kind `matmulavx128_*` files.

## Risks
- This unit is highly tuned and generated, so subtle template regressions can affect both correctness and vectorized performance.
- The BLAS handoff path only triggers for specific stride patterns, so unusual descriptor layouts depend on slower fallback loops.
- Scratch-buffer allocation uses plain `malloc`; failures would follow libc behavior rather than a libgfortran-specific checked allocator.
- Bounds mismatches are not diagnosed unless runtime bounds checking is active.

## Test/Build Signals
- Compiled only when `HAVE_GFC_REAL_8` is set; AVX128 entry points also require `HAVE_AVX`, `HAVE_AVX128`, and `HAVE_FMA3` or `HAVE_FMA4`.
- There are no embedded tests in the file; practical validation comes from libgfortran intrinsic tests and x86 feature-specific build coverage.
