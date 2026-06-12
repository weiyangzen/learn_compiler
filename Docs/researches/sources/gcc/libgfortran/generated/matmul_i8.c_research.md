# Research: sources/gcc/libgfortran/generated/matmul_i8.c

## Purpose

This generated libgfortran source implements the Fortran `MATMUL` intrinsic for unsigned 8-byte integer arrays (`GFC_UINTEGER_8`). It supports matrix-matrix, vector-matrix, and matrix-vector forms by interpreting rank-1 operands as degenerate matrices. The file also contains multiple optimized kernels plus runtime CPU dispatch so one exported symbol can choose between BLAS, tuned blocked kernels, and scalar fallbacks.

## Important APIs and Data Structures

- `matmul_i8(...)`: exported entry point used by the runtime/front end to perform the operation.
- `blas_call`: function-pointer typedef matching a BLAS `gemm`-style routine. The front end can pass a callback for large contiguous cases.
- `gfc_array_m8`: descriptor type for the return and input arrays. The implementation pulls shape, rank, stride, extent, and base-address information from descriptor macros rather than raw dimensions.
- Descriptor macros and helpers from `libgfortran.h`:
  - `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`
  - `GFC_DIMENSION_SET`
  - `size0`, `xmallocarray`
  - `runtime_error`
- CPU-selection helpers:
  - `__builtin_cpu_is`
  - `__builtin_cpu_supports`
  - `__atomic_load_n`, `__atomic_store_n`
- Internal kernel variants:
  - `matmul_i8_vanilla`
  - `matmul_i8_avx`
  - `matmul_i8_avx2`
  - `matmul_i8_avx512f`
  - AMD-only `matmul_i8_avx128_fma3` / `matmul_i8_avx128_fma4` when those build flags are enabled.

## Control Flow

1. `matmul_i8` lazily resolves a function pointer the first time it is called.
2. On Intel CPUs it prefers `avx512f`, then `avx2+fma`, then `avx`. On AMD CPUs it prefers AVX128 FMA3/FMA4 variants when compiled in. Otherwise it keeps the vanilla kernel.
3. The selected implementation validates the operand ranks with `assert`, then either allocates `retarray->base_addr` and initializes descriptor dimensions or, if the destination already exists and bounds checking is enabled, verifies that result extents match the implied output shape.
4. The kernel normalizes rank-1 arguments:
   - rank-1 `a` becomes `[1,count]`
   - rank-1 `b` becomes `[count,1]`
5. It checks the contraction dimension `count` against `extent(b,0)` and raises `runtime_error` on mismatch.
6. Computation then follows one of several paths:
   - BLAS handoff when `try_blas` is nonzero, key strides are unit/contiguous enough, the problem volume exceeds `blas_limit^3`, and dimensions are all greater than 1.
   - A tuned blocked kernel when `rxstride == 1 && axstride == 1 && bxstride == 1 && rank(b) != 1`. This path packs tiles of `a` into a temporary `t1` buffer, processes blocks up to 512x256x256, and uses 4x4 style unrolling.
   - A simpler contiguous fast path when `rxstride == 1 && aystride == 1 && bxstride == 1`.
   - A vector-specialized path when `a` is rank 1.
   - Two generic scalar fallbacks:
     - zero result then accumulate in `y,n,x` order when `axstride < aystride`, which is treated as the transpose-friendly case
     - otherwise compute each output element with an inner dot-product loop.
7. Optimized blocked kernels free the temporary `t1` buffer before returning.

The file comments explicitly call out the transpose-temporary case. The generic fallback changes loop order based on stride layout so `MATMUL(TRANSPOSE(A), B)` avoids the less cache-friendly update pattern.

## Dependencies

- `libgfortran.h` is the dominant dependency and provides descriptor layout, allocation, runtime error handling, compile options, export macros, and target feature gating.
- `<string.h>` is included, although this file’s visible logic is dominated by descriptor and arithmetic work rather than string processing.
- `<assert.h>` is used for shape/rank assumptions and BLAS callback expectations.
- Optional build-time feature macros shape the file substantially:
  - `HAVE_GFC_UINTEGER_8`
  - `HAVE_AVX`, `HAVE_AVX2`, `HAVE_AVX512F`
  - `HAVE_FMA3`, `HAVE_FMA4`, `HAVE_AVX128`

## Integration Points

- The front end/runtime can provide:
  - `try_blas` flags controlling whether BLAS is considered and whether transpose/conjugation flags are forced for the operands.
  - `blas_limit` threshold controlling when large problems switch to `gemm`.
  - `gemm` callback implementing the actual external BLAS operation.
- This function integrates with libgfortran array descriptors by allocating the result buffer only when the destination descriptor is not preallocated.
- Runtime bounds checking is controlled through the global `compile_options.bounds_check`, so behavior differs between checked and unchecked builds.
- The implementation is generated, so it likely participates in a family of type-specialized `MATMUL` sources sharing the same template structure.

## Risks

- The optimized kernels are large and heavily unrolled, which raises maintenance risk and makes subtle indexing bugs difficult to audit manually.
- BLAS handoff depends on stride sign and unit-stride assumptions; unusual descriptors with nonpositive leading dimensions are intentionally rejected from that path.
- `malloc` is used for the packed temporary tile buffer in tuned kernels without a visible null check in this file, implying reliance on runtime/environment behavior or upstream conventions.
- Integer multiplication and accumulation are performed directly in `GFC_UINTEGER_8`, so overflow follows the target integer semantics rather than any widened-accumulator policy.
- The runtime dispatch caches the chosen kernel globally per process. That is efficient, but it assumes the selected CPU feature set is valid for all later calls.
- The transpose-sensitive loop-order heuristic is stride-based. Any descriptor pattern that mimics transpose strides but carries unusual aliasing/layout could interact with cache behavior in nonobvious ways.

## Test/Build Signals

- Build inclusion is gated by `#if defined(HAVE_GFC_UINTEGER_8)`, so targets without 8-byte unsigned integer support omit the file.
- Additional code is conditionally compiled for AVX/AVX2/AVX512F and AMD FMA variants, giving clear build-signal points for architecture coverage.
- Presence of both `export_proto(matmul_i8)` and multiple internal variants indicates this file is intended to compile as a public runtime entry plus private optimized helpers.
- Assertions cover rank assumptions and BLAS callback presence in optimized handoff cases, which provides some debug-build signal but not full runtime validation in release builds.
- Error strings around extent mismatches and bounds-checked return shapes show the expected negative-test surface for runtime validation.
