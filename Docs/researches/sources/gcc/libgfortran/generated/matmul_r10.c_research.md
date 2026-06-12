# Research: sources/gcc/libgfortran/generated/matmul_r10.c

## Purpose

This generated libgfortran source implements the Fortran `MATMUL` intrinsic for 10-byte real arrays (`GFC_REAL_10`). It supports rank-2 matrix multiplication plus the vector-matrix and matrix-vector cases represented through rank-1 descriptors. The file includes runtime CPU dispatch, optional BLAS delegation, tuned blocked kernels, and scalar fallbacks.

## Important APIs and Data Structures

- `matmul_r10(...)`: exported entry point for real(kind=10) matmul.
- `blas_call`: callback typedef matching the BLAS `gemm` calling convention specialized to `GFC_REAL_10`.
- `gfc_array_r10`: descriptor type for return and input arrays.
- Descriptor/runtime helpers from `libgfortran.h`:
  - `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`
  - `GFC_DIMENSION_SET`
  - `xmallocarray`, `size0`
  - `runtime_error`
- CPU and dispatch support:
  - `__builtin_cpu_is`
  - `__builtin_cpu_supports`
  - `__atomic_load_n`, `__atomic_store_n`
- Internal kernel variants parallel the integer file:
  - `matmul_r10_vanilla`
  - `matmul_r10_avx`
  - `matmul_r10_avx2`
  - `matmul_r10_avx512f`
  - AMD-specific `matmul_r10_avx128_fma3` / `matmul_r10_avx128_fma4` when enabled.

## Control Flow

1. The public `matmul_r10` lazily chooses and caches an implementation function pointer.
2. CPU dispatch prefers:
   - Intel: `avx512f`, then `avx2` with `fma`, then `avx`
   - AMD: AVX128 FMA3 or FMA4 variants when available at build time
   - otherwise the vanilla implementation
3. The selected kernel asserts legal operand ranks and prepares the destination:
   - allocates and initializes descriptor dimensions when `retarray->base_addr == NULL`
   - otherwise performs bounds-checked result-shape validation when enabled
4. Rank-1 operands are normalized into degenerate matrix forms, and the contraction size `count` is checked against `extent(b,0)`.
5. The implementation selects among several execution strategies:
   - BLAS handoff when `try_blas` is enabled, relevant strides are unit-compatible, matrix volume exceeds `blas_limit^3`, and dimensions are all larger than 1.
   - A large tuned blocked kernel when destination, left x-stride, and right x-stride are unit stride and `b` is rank 2. This path packs tiles from `a` into a temporary buffer and uses block sizes around 512/256 with explicit register-style accumulators.
   - A simpler contiguous fast path when `rxstride == 1 && aystride == 1 && bxstride == 1`.
   - A rank-1-`a` specialized dot-product loop.
   - Generic scalar fallbacks:
     - accumulation into zero-initialized destination when `axstride < aystride`
     - per-element dot products otherwise
6. The file comments explain that stride inspection is also used to recognize the frequent `MATMUL(TRANSPOSE(A), B)` pattern and choose a loop order that is more appropriate for that layout.
7. Temporary packing buffers allocated for tuned kernels are released with `free(t1)` before returning.

## Dependencies

- `libgfortran.h` supplies descriptor accessors, allocation helpers, compile options, export/internal macros, and runtime error functions.
- `<string.h>` is included alongside `<assert.h>`, though the visible algorithm is centered on arithmetic and descriptor handling.
- Build and specialization are gated by:
  - `HAVE_GFC_REAL_10`
  - optional architecture flags `HAVE_AVX`, `HAVE_AVX2`, `HAVE_AVX512F`
  - AMD-related `HAVE_FMA3`, `HAVE_FMA4`, `HAVE_AVX128`

## Integration Points

- The front end or caller can pass:
  - `try_blas` to permit BLAS usage and supply transpose/conjugation hints through bit flags
  - `blas_limit` to set the problem-size threshold for BLAS use
  - `gemm` as the external BLAS implementation
- Result allocation is integrated with the libgfortran descriptor model, so callers may provide either an allocated destination or a null-backed descriptor.
- The runtime dispatch model integrates with host CPU feature detection rather than compile-time multiversioning alone, letting one binary adapt at runtime.
- This source is part of a generated family of type-specialized `MATMUL` implementations sharing the same overall template as the integer variant.

## Risks

- Extended-precision `GFC_REAL_10` behavior can be target-specific, so correctness and performance characteristics may vary more across architectures than for standard 4- or 8-byte reals.
- The optimized blocked kernels are large and index-heavy, making manual auditing difficult and increasing the chance of subtle template bugs.
- The BLAS path assumes a compatible `gemm` implementation for `GFC_REAL_10`; that is a narrower ecosystem than common float/double BLAS support.
- `malloc` for the packed temporary buffer is not visibly checked for failure inside this file.
- Cached runtime dispatch is efficient but assumes a single process-wide kernel choice remains valid once discovered.
- Numerical accumulation order differs between blocked, BLAS, and scalar paths, so floating-point roundoff could vary across execution strategies.

## Test/Build Signals

- `#if defined(HAVE_GFC_REAL_10)` is the main build-presence gate.
- Architecture-specific sections are clearly isolated with `HAVE_AVX*` and FMA feature macros, which is a strong signal for conditional build and target-matrix testing.
- Assertions cover rank expectations and BLAS callback presence in the optimized handoff path.
- Runtime error messages around argument- and result-extent mismatches expose the intended failure surface for checked builds.
- The dual structure of runtime-dispatched entry point plus plain vanilla fallback indicates the expected build outputs on targets with and without the optimized architecture macros.
