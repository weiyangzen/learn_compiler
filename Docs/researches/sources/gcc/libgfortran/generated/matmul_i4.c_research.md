# Research: sources/gcc/libgfortran/generated/matmul_i4.c

## Purpose

This generated libgfortran runtime source implements the Fortran `MATMUL` intrinsic for unsigned 4-byte integer arrays (`GFC_UINTEGER_4`). It provides the same operational coverage as the neighboring `i2` variant: matrix-matrix multiplication, rank-1 operand normalization, optional BLAS delegation, cache-aware blocked multiplication, and CPU-specific dispatch through one exported entrypoint.

## Important APIs And Data Structures

- `void matmul_i4(gfc_array_m4 *retarray, gfc_array_m4 *a, gfc_array_m4 *b, int try_blas, int blas_limit, blas_call gemm)`: exported entrypoint for this scalar kind.
- `blas_call`: GEMM callback typedef specialized so the scalar parameters and matrices use `GFC_UINTEGER_4`.
- `gfc_array_m4`: libgfortran array descriptor type for unsigned 4-byte integer operands/results.
- Descriptor and runtime macros/helpers:
  - `GFC_DESCRIPTOR_RANK`
  - `GFC_DESCRIPTOR_EXTENT`
  - `GFC_DESCRIPTOR_STRIDE`
  - `GFC_DIMENSION_SET`
  - `xmallocarray`
  - `runtime_error`
  - `compile_options.bounds_check`
- Internal implementations:
  - `matmul_i4_vanilla`
  - `matmul_i4_avx`
  - `matmul_i4_avx2`
  - `matmul_i4_avx512f`
  - `matmul_i4_avx128_fma3`
  - `matmul_i4_avx128_fma4`
- Temporary blocked-kernel workspace `t1`, now allocated as `GFC_UINTEGER_4` elements.

## Control Flow

The public `matmul_i4` is a dispatch wrapper. On first use it selects a function implementation based on runtime CPU detection, caches that pointer with relaxed atomics, and then calls it. The preference order is Intel AVX512F, then Intel AVX2+FMA, then Intel AVX, then AMD AVX128 FMA3/FMA4, with `matmul_i4_vanilla` as the default.

Every implementation shares the same algorithm skeleton:

1. Check that `a` or `b` is rank 2.
2. Allocate and shape `retarray` when the caller has not preallocated it.
3. When bounds checking is active, validate any preexisting result descriptor against the computed output extents.
4. Convert rank/stride metadata into normalized `xcount`, `ycount`, `count`, `axstride`, `aystride`, `bxstride`, `bystride`, `rxstride`, and `rystride`.
5. Treat rank-1 operands as degenerate matrices:
   - `a` rank 1 becomes a row matrix
   - `b` rank 1 becomes a column matrix
6. Abort on inner-dimension mismatch.
7. Execute one of the same branch families seen in `matmul_i2`:
   - BLAS GEMM for large regular problems
   - tuned blocked kernel for contiguous matrix-matrix cases
   - contiguous dot-product specialization
   - rank-1-left-operand specialization
   - transpose-sensitive accumulation order when `axstride < aystride`
   - generic scalar fallback

The tuned kernel again uses a packed A tile buffer and an unrolled 4x4 update strategy over `jj`, `ll`, and `ii` tiles. The shape and control flow are effectively the same as the `i2` file, but all arithmetic and temporaries are widened to the `GFC_UINTEGER_4` scalar type.

## Dependencies

- `libgfortran.h` is the main structural dependency for descriptors, runtime helpers, and export/internal declaration macros.
- Standard headers:
  - `<string.h>`
  - `<assert.h>`
- Build-time feature guards:
  - `HAVE_GFC_UINTEGER_4`
  - `HAVE_AVX`
  - `HAVE_AVX2`
  - `HAVE_AVX512F`
  - `HAVE_FMA3`
  - `HAVE_FMA4`
  - `HAVE_AVX128`
- GCC runtime/compiler features:
  - CPU feature builtins
  - relaxed atomic load/store for dispatcher caching

## Integration Points

- `matmul_i4` is the runtime integration boundary for Fortran `MATMUL` on this specific integer kind.
- BLAS integration is callback-based, allowing the front end or surrounding runtime glue to decide whether and how to supply a GEMM implementation.
- The file follows the same generated naming and structure conventions as other `matmul_*` files, which strongly implies that upstream maintenance happens at the generator/template level.
- Result allocation and bounds semantics are delegated to libgfortran’s descriptor conventions, so callers interact through Fortran array descriptors rather than bespoke memory ownership APIs.

## Risks

- Unsigned 32-bit multiplication and accumulation can overflow silently; there is no widening accumulator or saturation logic.
- The generated, duplicated architecture bodies increase the chance of template-propagated bugs across all specializations.
- The blocked kernel’s manual packing arithmetic and remainder handling remain a maintenance hotspot, especially because the indexing is intentionally transformed into BLAS-style 1-based offsets.
- The BLAS path assumes the supplied callback matches the expected ABI and scalar type; the function pointer contract is not self-validating beyond an `assert(gemm != NULL)`.
- Runtime dispatch is CPU-vendor-sensitive and intentionally architecture-specific, so unsupported or misdetected environments fall back to vanilla performance characteristics.

## Test/Build Signals

- Successful compilation depends on whether the build defines `HAVE_GFC_UINTEGER_4`; without it, the file contributes no implementation.
- ISA-specific builds can include or exclude AVX/AVX2/AVX512F and AMD AVX128 FMA variants, so build matrix coverage matters for this file.
- Runtime correctness signals are mainly error-path behavior:
  - bounds mismatch triggers `runtime_error`
  - incompatible inner extents trigger `runtime_error`
  - zero-dimension cases short-circuit safely
- Dispatch caching suggests tests should verify both first-call CPU probing and repeated calls after the function pointer is stored.
- There are no file-local unit tests or build scripts here; the signal is integration through libgfortran compilation and execution of Fortran `MATMUL` cases that map to this scalar kind.
