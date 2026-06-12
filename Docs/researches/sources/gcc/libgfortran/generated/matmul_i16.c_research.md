# Research: sources/gcc/libgfortran/generated/matmul_i16.c

## Purpose
This generated libgfortran runtime source implements the Fortran `MATMUL` intrinsic for unsigned 16-byte integer arrays (`GFC_UINTEGER_16`, descriptor type `gfc_array_m16`). It covers matrix-matrix and mixed rank-1/rank-2 multiplication, auto-allocates the destination when needed, and chooses among BLAS, tuned blocked kernels, and scalar fallbacks depending on layout and CPU capabilities.

## Important APIs and Data Structures
- `void matmul_i16(gfc_array_m16 *retarray, gfc_array_m16 *a, gfc_array_m16 *b, int try_blas, int blas_limit, blas_call gemm)`: exported runtime entry point for this type specialization.
- `typedef void (*blas_call)(...)`: BLAS callback signature specialized for `GFC_UINTEGER_16`.
- `gfc_array_m16`: libgfortran descriptor type carrying base pointer, extents, strides, and dimension metadata.
- Core descriptor/runtime macros and helpers:
  - `GFC_DESCRIPTOR_RANK`
  - `GFC_DESCRIPTOR_EXTENT`
  - `GFC_DESCRIPTOR_STRIDE`
  - `GFC_DIMENSION_SET`
  - `xmallocarray`
  - `size0`
  - `runtime_error`
- Dispatch and specialization helpers:
  - cached function pointer `matmul_p`
  - `matmul_i16_avx`
  - `matmul_i16_avx2`
  - `matmul_i16_avx512f`
  - declared AMD-specific variants `matmul_i16_avx128_fma3` and `matmul_i16_avx128_fma4`
  - `matmul_i16_vanilla`

## Control Flow
1. `matmul_i16` is the only public symbol in this file. On first call it selects the best available implementation for the current CPU, stores it atomically, and invokes it.
2. The selected implementation establishes operand/result shape information:
   - allocates `retarray` when `base_addr` is null
   - validates preallocated destination extents when bounds checking is enabled
   - normalizes rank-1 operands into implicit row/column matrices
   - computes strides and extents for result traversal
3. The implementation rejects incompatible inner dimensions with `runtime_error`.
4. It then attempts increasingly general execution modes:
   - BLAS `gemm` if `try_blas` is enabled, strides are BLAS-compatible, the cubic work estimate exceeds `blas_limit`, and dimensions are all greater than 1.
   - A tuned blocked kernel for contiguous rank-2 operands/results. This path zeroes the destination, packs tiles from `a` into a temporary `t1` buffer, and updates `c` with 4x4-style unrolled inner loops over 512x256x256 tiles.
   - A scalar contiguous fast path for `rxstride == 1 && aystride == 1 && bxstride == 1`.
   - A scalar vector/matrix path when `a` is rank 1.
   - A transpose-sensitive accumulation path when `axstride < aystride`.
   - A final generic scalar dot-product path.
5. Specialized AVX/AVX2/AVX512F bodies mirror the vanilla control structure but are compiled with per-function target attributes for ISA-specific code generation.

## Dependencies
- `libgfortran.h` is the key internal dependency for descriptors, export macros, allocation helpers, and runtime error handling.
- `<assert.h>` provides shape and BLAS precondition assertions.
- `<string.h>` is included but not essential to the visible logic.
- CPU feature selection depends on GCC builtins and target attributes:
  - `__builtin_cpu_is`
  - `__builtin_cpu_supports`
  - `__attribute__((__target__(...)))`
  - `__atomic_load_n` / `__atomic_store_n`
- Compile-time feature gates:
  - `HAVE_GFC_UINTEGER_16`
  - `HAVE_AVX`, `HAVE_AVX2`, `HAVE_AVX512F`
  - `HAVE_FMA3`, `HAVE_FMA4`, `HAVE_AVX128`

## Integration Points
- Used by GNU Fortran generated code for `MATMUL` on 16-byte unsigned integer kind values.
- Integrates with optional BLAS acceleration through the front-end-provided `gemm` callback and the `try_blas`/`blas_limit` policy inputs.
- Fits into the generated `matmul.m4` family: structure, dispatch logic, and loop strategies are shared with sibling files, but this instance is specialized to `GFC_UINTEGER_16`.
- Depends on libgfortran array descriptors being correctly constructed by the caller; stride and extent interpretation is central to every path.

## Risks
- Accumulation is performed in `GFC_UINTEGER_16`, so overflow behavior follows the type’s modular arithmetic rather than widening accumulation.
- The file duplicates large kernels across ISA variants and the vanilla path; generator defects would propagate broadly and be expensive to audit manually.
- The blocked kernel uses a heap-allocated temporary buffer without a visible null check in this source.
- CPU dispatch is intentionally narrow and only recognizes certain Intel/AMD x86 feature combinations; unsupported vendors or architectures always use the vanilla implementation.
- BLAS routing assumes the callback can honor this unusual integer specialization and the chosen transpose flags; mismatched external integration would be hard to diagnose from this layer.
- Because address computation is stride-driven, incorrect descriptor metadata can silently produce wrong results or out-of-bounds access before higher-level code notices.

## Test/Build Signals
- Build inclusion is gated by `HAVE_GFC_UINTEGER_16`, indicating platform/toolchain support for this 16-byte unsigned integer runtime type.
- Additional build signals come from the per-ISA `#ifdef` blocks; specialized kernels exist only when the corresponding target features are enabled at build time.
- Runtime assertions and `runtime_error` checks indicate expected validation scenarios:
  - at least one operand must be rank 2
  - destination extents must match inferred extents
  - the shared inner dimension must agree
- The multiple execution paths imply useful coverage categories: first-call CPU dispatch, repeated-call cached dispatch, BLAS vs non-BLAS routing, rank-1 operand handling, contiguous blocked-kernel execution, and transpose-sensitive scalar fallbacks.
- Because the source is generated and structurally parallel to other `matmul_*` files, successful build/test results here also act as a signal for the generator pipeline’s consistency for this type family.
