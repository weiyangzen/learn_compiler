# Research: sources/gcc/libgfortran/generated/matmul_r16.c

## Purpose
`matmul_r16.c` provides the libgfortran runtime implementation of the Fortran `MATMUL` intrinsic for `REAL(16)` arrays. It handles matrix-matrix and matrix-vector forms, supports rank-1 operands through implicit row/column promotion, allocates the destination when needed, and chooses among BLAS, tuned blocked kernels, or scalar fallback loops depending on strides, sizes, and CPU capabilities.

## Important APIs and Data Structures
- `void matmul_r16(gfc_array_r16 *retarray, gfc_array_r16 *a, gfc_array_r16 *b, int try_blas, int blas_limit, blas_call gemm)`: exported entry point used by the front end/runtime.
- `typedef void (*blas_call)(...)`: callback signature for a type-specific BLAS `gemm` routine supplied by the front end.
- `gfc_array_r16`: libgfortran descriptor type for `REAL(16)` arrays; the implementation relies on descriptor rank, extent, stride, base address, and offset fields.
- Descriptor macros from `libgfortran.h`: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`.
- Runtime helpers: `xmallocarray`, `size0`, `runtime_error`, `compile_options.bounds_check`.
- Internal implementations:
  - `matmul_r16_vanilla`
  - architecture-specific clones such as `matmul_r16_avx`, `matmul_r16_avx2`, `matmul_r16_avx512f`
  - AMD-specific AVX128/FMA variants when enabled at build time
- Dispatch cache: a static function pointer `matmul_p` selected once and stored via `__atomic_store_n`.

## Control Flow
The public `matmul_r16` function lazily selects an implementation on first call. It starts from `matmul_r16_vanilla`, then checks CPU vendor and ISA support with `__builtin_cpu_is` and `__builtin_cpu_supports`, preferring AVX512F, then AVX2+FMA, then AVX for Intel, and AVX128 FMA3/FMA4 variants for AMD when those variants were compiled in. The chosen function pointer is cached atomically and reused on later calls.

Inside the selected implementation, the code first validates that at least one operand is rank 2, then derives logical matrix dimensions from descriptors. Rank-1 `a` is treated as a `1 x count` row matrix; rank-1 `b` is treated as a `count x 1` column matrix. If `retarray->base_addr` is null, the routine sets descriptor bounds/strides and allocates result storage. If storage already exists and bounds checking is enabled, it verifies result extents against the implied output shape and raises `runtime_error` on mismatch. It also rejects incompatible inner dimensions when `extent(a,1)` or the rank-1 length does not match `extent(b,0)`.

After setup, execution follows a tiered path:
- BLAS fast path: used when `try_blas` is nonzero, result stride/layout is compatible, operand strides imply a transposable dense layout, and `xcount * ycount * count` exceeds `blas_limit^3`. The code derives `transa`/`transb`, leading dimensions, and calls the supplied `gemm`.
- Tuned blocked kernel: used when result, `a`, and `b` have unit-major strides and `b` is rank 2. This path zeroes `c`, allocates a temporary packing buffer `t1`, tiles over `j`, `l`, and `i` blocks, packs pieces of `a`, and updates `4x4` microtiles with scalar accumulators.
- Scalar contiguous path: used for layouts where `aystride == 1`, `bxstride == 1`, and result is contiguous in the x dimension.
- Rank-1 `a` specialized path: computes vector-by-matrix products directly.
- Generic fallback paths: either accumulate directly into zeroed destination when `axstride < aystride` (matching the non-transposed access preference described in the header comment) or compute each destination element with an explicit inner sum otherwise.

## Dependencies
- `libgfortran.h` supplies descriptor definitions, runtime macros, memory helpers, and compile options.
- Standard headers:
  - `<string.h>` is included, although this generated file’s core logic does not visibly use many string APIs.
  - `<assert.h>` is used for structural assumptions and BLAS callback presence.
- Compiler builtins:
  - `__builtin_cpu_is`
  - `__builtin_cpu_supports`
  - `__atomic_load_n`
  - `__atomic_store_n`
- Conditional compilation gates:
  - `HAVE_GFC_REAL_16`
  - `HAVE_AVX`, `HAVE_AVX2`, `HAVE_AVX512F`
  - `HAVE_FMA3`, `HAVE_FMA4`, `HAVE_AVX128`

## Integration Points
- Called from the GNU Fortran runtime when compiled Fortran code lowers `MATMUL` on `REAL(16)` operands to library calls.
- Cooperates with front-end BLAS integration through the `try_blas`, `blas_limit`, and `gemm` parameters.
- Depends on libgfortran descriptor conventions for rank-1 and rank-2 arrays, including non-unit and transposed strides from temporaries such as `TRANSPOSE(A)`.
- Shares a generated-template structure with sibling files like `matmul_r4.c` and `matmul_r17.c`, implying fixes or behavior changes are likely produced centrally rather than edited only here.

## Risks
- This is generated, highly duplicated performance code; hand edits can diverge from the generator and be overwritten later.
- CPU dispatch is vendor-sensitive. Unsupported or misdetected feature combinations fall back to vanilla behavior, which is correct but potentially slower.
- The tuned kernel allocates `t1` with `malloc` and does not visibly null-check the result; failure semantics therefore rely on platform/runtime behavior.
- Large parts of the implementation depend on subtle stride assumptions. Regressions in descriptor interpretation could silently affect transposed temporaries, rank-1 promotion, or destination aliasing expectations.
- BLAS invocation requires consistent leading dimensions and transpose flags; incorrect `try_blas` bits or callback wiring would produce wrong answers outside the local fallback code.
- `REAL(16)` support is conditional and platform dependent, so this file may not be compiled or exercised on many targets.

## Test/Build Signals
- The file is guarded by `#if defined(HAVE_GFC_REAL_16)`, so build configuration determines whether it participates at all.
- Additional optimized bodies are only compiled when ISA feature macros such as `HAVE_AVX2` or `HAVE_AVX512F` are enabled.
- Bounds-check error paths indicate expected runtime validation coverage when libgfortran is built or run with bounds checking enabled.
- The presence of BLAS hooks and multiple fallback paths suggests test coverage should include:
  - rank-1 by rank-2 and rank-2 by rank-1 forms
  - transposed temporary inputs
  - mismatched extents and preallocated result shape errors
  - BLAS-enabled versus non-BLAS execution
  - targets with and without `REAL(16)` and advanced ISA support
