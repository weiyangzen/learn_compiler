# Research: sources/gcc/libgfortran/generated/matmul_r17.c

## Purpose
`matmul_r17.c` implements libgfortran’s `MATMUL` runtime for `REAL(17)` arrays. It is a generated specialization of the generic matrix multiplication runtime, providing shape handling, optional result allocation, runtime bounds validation, BLAS delegation for large dense cases, and CPU-dispatched optimized kernels for supported targets.

## Important APIs and Data Structures
- `void matmul_r17(gfc_array_r17 *retarray, gfc_array_r17 *a, gfc_array_r17 *b, int try_blas, int blas_limit, blas_call gemm)`: exported entry point.
- `blas_call`: function-pointer type matching the `REAL(17)` BLAS `gemm` ABI expected by the front end.
- `gfc_array_r17`: Fortran array descriptor carrying base pointer, dimensional metadata, strides, and offset for `REAL(17)` storage.
- Descriptor/memory/runtime macros and helpers:
  - `GFC_DESCRIPTOR_RANK`
  - `GFC_DESCRIPTOR_EXTENT`
  - `GFC_DESCRIPTOR_STRIDE`
  - `GFC_DIMENSION_SET`
  - `xmallocarray`
  - `size0`
  - `runtime_error`
- Internal worker variants:
  - generic `matmul_r17_vanilla`
  - `matmul_r17_avx`
  - `matmul_r17_avx2`
  - `matmul_r17_avx512f`
  - optional AMD AVX128 FMA3/FMA4 variants
- Cached dispatch pointer `matmul_p` initialized once with relaxed atomics.

## Control Flow
The exported `matmul_r17` wrapper performs one-time runtime dispatch. It loads `matmul_p`; if unset, it chooses the best compiled implementation based on CPU vendor and supported features, then stores that function pointer and invokes it. Intel prefers AVX512F, then AVX2+FMA, then AVX. AMD can select AVX128 FMA3/FMA4 variants when available. Otherwise the wrapper retains `matmul_r17_vanilla`.

Worker bodies start by interpreting the operand descriptors as matrices. The code requires that at least one operand has rank 2. A rank-1 left operand becomes a single-row matrix; a rank-1 right operand becomes a single-column matrix. Result allocation happens lazily when the destination descriptor has no base address. If the caller supplied storage and `compile_options.bounds_check` is enabled, the implementation validates the output extents against the implied result dimensions. It separately checks the contract dimension between `a` and `b` and raises `runtime_error` if they are incompatible.

Computation then follows several mutually exclusive paths:
- BLAS path for sufficiently large dense-compatible layouts. The code computes `m`, `n`, `k`, leading dimensions, transpose/conjugate flags from `try_blas`, and calls `gemm`.
- Tuned blocked kernel for fully contiguous matrix-matrix cases (`rxstride == 1`, `axstride == 1`, `bxstride == 1`, and rank-2 `b`). This path zeroes the result, allocates a packed temporary tile buffer, iterates over `512 x 256 x 256`-style sections, and updates `4x4` result tiles with many scalar accumulators.
- Simplified contiguous scalar kernels for cases where `a` and `b` expose contiguous inner dimensions.
- Dedicated rank-1-left-operand path for vector-matrix multiplication.
- Generic fallback loops, choosing either direct accumulation into a zeroed destination when `axstride < aystride` or per-element dot products otherwise. This aligns with the comment that transposed temporaries change the preferred loop order.

## Dependencies
- `libgfortran.h` for descriptor machinery, runtime error support, allocation, and compile options.
- `<assert.h>` for invariants such as operand-rank assumptions and BLAS callback non-nullness in the BLAS path.
- `<string.h>` is included as part of the generated template environment.
- GCC/Clang-compatible builtins for runtime CPU detection and atomic function-pointer caching.
- Build-time feature macros:
  - `HAVE_GFC_REAL_17`
  - `HAVE_AVX`
  - `HAVE_AVX2`
  - `HAVE_AVX512F`
  - optional FMA/AVX128 gates for AMD-specific variants

## Integration Points
- Serves the Fortran front end’s lowering of `MATMUL` for `REAL(17)` typed arrays.
- Integrates with optional external BLAS libraries through a callback rather than linking directly in this file.
- Relies on descriptor shapes/strides produced elsewhere in libgfortran and the compiler, including temporary descriptors created for `TRANSPOSE`.
- Mirrors sibling generated files for other real kinds, so cross-kind behavior is intended to stay structurally consistent apart from the scalar type and descriptor type.

## Risks
- `REAL(17)` is niche and target dependent, which increases the chance that this specialization receives less real-world exercise than common kinds.
- Generated code duplication means a logic defect may exist identically across many type-specialized files, while local edits risk drifting from the generator.
- Performance-specialized branches are controlled by stride predicates that are easy to misunderstand; subtle descriptor bugs can send execution down the wrong path or affect locality.
- BLAS correctness depends on the caller supplying a matching `gemm` implementation and appropriate `try_blas` flags.
- The tuned kernel uses manual packing, fixed tile sizes, and explicit scalar accumulators; this is efficient but hard to audit and susceptible to maintenance mistakes.

## Test/Build Signals
- The entire file is conditional on `HAVE_GFC_REAL_17`, so absence of that macro excludes the implementation from the build.
- Runtime includes explicit bounds-check failures and dimension mismatch errors, indicating observable negative-path behavior for tests.
- Presence of ISA-specific workers and dispatch logic implies useful coverage dimensions:
  - generic build with no ISA features
  - optimized builds that enable AVX/AVX2/AVX512F
  - rank-1 promotion cases
  - transposed input descriptors
  - large dense cases that cross the `blas_limit` threshold
  - preallocated destinations with correct and incorrect extents
