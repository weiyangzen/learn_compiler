# Research: sources/gcc/libgfortran/generated/matmul_c10.c

## Purpose

This file implements the libgfortran runtime entry point for the Fortran `MATMUL` intrinsic when the element type is `GFC_COMPLEX_10`. It supports matrix-matrix, vector-matrix, and matrix-vector multiplication through a single runtime path that interprets rank-1 operands as implicit row or column matrices. The file also contains architecture-specific implementations and a runtime dispatcher so the same ABI can select a tuned kernel based on detected CPU features.

## Important APIs and Data Structures

- `void matmul_c10(gfc_array_c10 *retarray, gfc_array_c10 *a, gfc_array_c10 *b, int try_blas, int blas_limit, blas_call gemm)`: exported runtime entry point.
- `typedef void (*blas_call)(...)`: callback type for a BLAS GEMM routine supplied by the front end/runtime integration layer.
- `gfc_array_c10`: descriptor-backed array type carrying `base_addr`, rank, dimensions, extents, strides, and offset.
- `GFC_COMPLEX_10`: scalar element type used in accumulators, temporary tiles, and destination storage.
- Descriptor helpers from `libgfortran.h`: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`, and `size0`.
- Runtime helpers: `xmallocarray` for result allocation, `runtime_error` for shape/bounds failures, and `compile_options.bounds_check` for optional runtime checking.
- CPU-specialized entry points:
  - `matmul_c10_avx`
  - `matmul_c10_avx2`
  - `matmul_c10_avx512f`
  - external/internal AMD-specific hooks `matmul_c10_avx128_fma3` and `matmul_c10_avx128_fma4`
  - `matmul_c10_vanilla` fallback
- Local macros used inside kernels:
  - `POW3(x)` for the BLAS threshold comparison
  - `min`/`max` for tiled loop bounds

## Control Flow

The file repeats one core algorithm shape across the specialized and vanilla implementations.

1. Entry and dispatch:
   - `matmul_c10` loads a cached function pointer `matmul_p` with `__atomic_load_n`.
   - On first use, it defaults to `matmul_c10_vanilla`.
   - For Intel CPUs it prefers `avx512f`, then `avx2+fma`, then `avx`.
   - For AMD CPUs it prefers the external AVX128 FMA3/FMA4 helpers when those build guards are enabled.
   - The chosen function pointer is cached with `__atomic_store_n` and then invoked.

2. Result descriptor setup:
   - Each kernel asserts that at least one operand is rank 2.
   - If `retarray->base_addr` is null, the code infers result extents from operand ranks/extents and allocates storage with `xmallocarray`.
   - If the result already exists and bounds checking is enabled, the code validates the output extents against the implied `MATMUL` shape.

3. Operand normalization:
   - Rank-1 `a` is treated as shape `[1,count]`.
   - Rank-1 `b` is treated as shape `[count,1]`.
   - The code computes `xcount`, `ycount`, `count`, and all operand/result strides from descriptors.
   - It explicitly rejects mismatched contraction extents with `runtime_error`.

4. Fast BLAS handoff:
   - If `try_blas` is nonzero, the result is contiguous in the first dimension, both inputs expose a BLAS-compatible contiguous dimension, and problem volume exceeds `POW3(blas_limit)`, the kernel builds GEMM parameters and calls `gemm`.
   - `try_blas & 2` and `try_blas & 4` force conjugate-transpose flags `"C"` for `A` and `B`; otherwise transpose flags are inferred from strides.
   - The BLAS path returns immediately on success.

5. Tuned blocked kernel:
   - If `rxstride == 1 && axstride == 1 && bxstride == 1` and `b` is rank 2, the implementation uses a blocked GEMM-like algorithm derived from Superscalar GEMM-based BLAS code.
   - The destination is zeroed first.
   - A temporary tile buffer `t1` is allocated and filled with packed slices of `A`.
   - Nested tile loops run over `j` in blocks of 512, `l` in blocks of 256, and `i` in blocks of 256.
   - Inner loops compute 4x4 and remainder fragments using scalar complex accumulators `f11` through `f44`.
   - `t1` is freed before returning.

6. Scalar fallback paths:
   - If the input layout is favorable for contiguous inner products, the code computes one output element at a time with a local accumulator `s`.
   - Rank-1 `a` gets a dedicated matrix-vector style path.
   - If `axstride < aystride`, the code first zeroes the destination and then accumulates in `y,n,x` order, which matches the file comment describing the preferred order for non-transposed input.
   - Otherwise it uses a direct dot-product style nested loop over `y`, `x`, and `n`.

## Dependencies

- `libgfortran.h` is the dominant dependency; the file relies on descriptor macros, type aliases, allocation helpers, runtime error handling, visibility/export helpers, and compile options declared there.
- `<string.h>` is included but not obviously used in the visible code paths.
- `<assert.h>` is used for rank checks and to require a non-null `gemm` callback before BLAS dispatch.
- Build-time feature macros gate almost all specialization:
  - `HAVE_GFC_COMPLEX_10`
  - `HAVE_AVX`, `HAVE_AVX2`, `HAVE_AVX512F`
  - `HAVE_FMA3`, `HAVE_FMA4`, `HAVE_AVX128`
- GCC builtins `__builtin_cpu_is` and `__builtin_cpu_supports` are required for runtime CPU selection.

## Integration Points

- This runtime function is called from the Fortran frontend/runtime boundary when compiled code lowers the `MATMUL` intrinsic for complex-10 operands.
- The caller may pass a BLAS GEMM function pointer and control flags through `try_blas`, `blas_limit`, and `gemm`, so this file is designed to cooperate with an external BLAS-enabled build/runtime configuration.
- The implementation depends on descriptor correctness from the surrounding libgfortran array ABI. Incorrect rank, stride, or extent metadata will lead either to `runtime_error` or incorrect addressing.
- The AMD-specific AVX128 FMA entry points are declared here but implemented elsewhere, so this file expects matching symbols when those build flags are enabled.
- The exported symbol shape and semantics must match generated frontend calls for complex-10 `MATMUL`.

## Risks

- The file is generated and contains large duplicated kernel bodies across AVX, AVX2, AVX512F, and vanilla paths, which raises maintenance risk if one copy is patched without regenerating peers.
- The blocked kernel allocates `t1` with `malloc` and does not check for allocation failure locally; failure behavior depends on the platform C library and broader runtime assumptions.
- BLAS dispatch is guarded by stride/size heuristics, but wrong `try_blas` flag usage could select transpose or conjugate-transpose modes that do not match the caller’s intent.
- The code mixes descriptor-based strides with hand-packed blocking logic. Any off-by-one issue in the generated indexing expressions would be difficult to audit because the inner loops are dense and highly unrolled.
- The function-pointer cache uses relaxed atomics. That is probably sufficient for idempotent one-time selection, but it assumes the target platforms and toolchain treat this simple publication pattern as safe for the function pointer.
- The file comment says transposed temporaries are detected by strides; incorrect stride metadata would route execution into a suboptimal or semantically wrong loop order.

## Test and Build Signals

- Positive build signal: the file is only compiled when `HAVE_GFC_COMPLEX_10` is defined, so the build system explicitly models whether this complex precision exists on the target.
- Positive build signal: CPU-specialized functions are separately gated by feature macros and target attributes, indicating the generated file is intended to compile under multiple x86 capability sets from one source.
- Positive runtime signal: extensive shape validation exists when `compile_options.bounds_check` is enabled, and contraction-dimension mismatches always raise `runtime_error`.
- Positive runtime signal: the code contains a plain scalar fallback, so correctness does not depend on BLAS or any SIMD specialization being present.
- Risk signal: there are no self-contained tests in this file, and no inline assertions verify the blocked-kernel scratch buffer size assumptions beyond the generated indexing discipline.
- Risk signal: the AMD optimized paths are only declared here, so link/build coverage must ensure the corresponding implementations are provided when the guards enable them.
