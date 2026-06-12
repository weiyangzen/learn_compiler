# Research: sources/gcc/libgfortran/generated/matmul_r4.c

## Purpose
`matmul_r4.c` implements the GNU Fortran runtime version of the `MATMUL` intrinsic for `REAL(4)` values. It is the single-precision specialization of a generated matmul template and covers descriptor-based shape resolution, result allocation, bounds checking, BLAS offload for large dense problems, tuned blocked kernels for favorable layouts, and generic scalar fallbacks for all remaining cases.

## Important APIs and Data Structures
- `void matmul_r4(gfc_array_r4 *retarray, gfc_array_r4 *a, gfc_array_r4 *b, int try_blas, int blas_limit, blas_call gemm)`: public runtime API.
- `blas_call`: callback ABI for a single-precision BLAS `gemm` routine.
- `gfc_array_r4`: libgfortran descriptor for `REAL(4)` arrays; the code uses its rank, extents, strides, base address, dimensions, and offset.
- Core descriptor/runtime helpers:
  - `GFC_DESCRIPTOR_RANK`
  - `GFC_DESCRIPTOR_EXTENT`
  - `GFC_DESCRIPTOR_STRIDE`
  - `GFC_DIMENSION_SET`
  - `xmallocarray`
  - `size0`
  - `runtime_error`
  - `compile_options.bounds_check`
- Internal implementations selected by dispatch:
  - `matmul_r4_vanilla`
  - `matmul_r4_avx`
  - `matmul_r4_avx2`
  - `matmul_r4_avx512f`
  - optional AMD AVX128/FMA variants
- Static dispatch cache `matmul_p` storing the chosen worker.

## Control Flow
`matmul_r4` first loads a cached function pointer. If no implementation was selected yet, it defaults to `matmul_r4_vanilla` and probes CPU vendor/features. Intel systems prefer AVX512F, then AVX2+FMA, then AVX. AMD systems may use AVX128 FMA3/FMA4 variants when those were compiled in. The chosen function is stored atomically and called for the current request and all subsequent ones.

The selected worker interprets the inputs through libgfortran descriptors. At least one input must be rank 2. Rank-1 `a` is promoted to a row matrix and rank-1 `b` to a column matrix, which also allows vector-matrix and matrix-vector `MATMUL` forms. When the result descriptor is unallocated, the function fills in result dimensions and allocates storage. If the destination already exists and bounds checking is active, it validates each exposed result dimension. It also checks that the inner multiplication extent matches between operands and reports a runtime error otherwise.

Once dimensions and strides are known, the worker chooses among execution strategies:
- BLAS delegation when `try_blas` is enabled, operand/result layout is dense enough, and the problem size exceeds the cubic `blas_limit` threshold. The code computes transpose flags and leading dimensions from strides, then calls the supplied `gemm`.
- A blocked kernel derived from an older GEMM-style algorithm when result, left operand, and right operand all have unit x-strides and `b` is rank 2. This path zeroes `c`, packs tiles of `a` into a temporary `t1` buffer, and applies nested tile loops with `4x4` accumulation.
- Contiguous scalar kernels for layouts where the relevant inner dimensions are unit stride.
- A dedicated path for rank-1 `a`.
- Two generic fallbacks: one accumulation-oriented branch selected when `axstride < aystride`, and one branch that computes each destination element as an explicit dot product. The branch split reflects the file comment about different loop orders for ordinary and transposed-temporary inputs.

## Dependencies
- `libgfortran.h` is the main dependency, providing descriptors, runtime helpers, and build/runtime configuration.
- `<assert.h>` is used for sanity checks.
- `<string.h>` comes from the generated template includes.
- Builtins and atomics:
  - `__builtin_cpu_is`
  - `__builtin_cpu_supports`
  - `__atomic_load_n`
  - `__atomic_store_n`
- Conditional compilation controls:
  - `HAVE_GFC_REAL_4`
  - `HAVE_AVX`
  - `HAVE_AVX2`
  - `HAVE_AVX512F`
  - optional AMD-oriented `HAVE_FMA3`, `HAVE_FMA4`, `HAVE_AVX128`

## Integration Points
- Invoked by generated GNU Fortran code for single-precision `MATMUL` operations routed into libgfortran.
- Uses a BLAS callback interface instead of directly binding to one BLAS library, leaving that integration decision to higher layers.
- Assumes descriptor semantics consistent with the rest of libgfortran, especially for temporaries and nontrivial strides.
- Shares structure with other generated `matmul_r*.c` files, making it a representative member of a broader generated runtime family.

## Risks
- Because `REAL(4)` is common, any bug here has broad user impact despite the implementation’s complexity and conditional branching.
- Dispatch, BLAS thresholding, and stride-based specialization create many behavior combinations that can be correct but unevenly tested.
- The blocked kernel uses manual packing and fixed tile sizes, which improves performance but makes correctness review difficult.
- Temporary allocation for `t1` is freed on the normal tuned-kernel exit path, but the lack of explicit allocation failure handling means robustness depends on surrounding runtime expectations.
- The file is generated, so direct local maintenance can be fragile if the upstream template changes.

## Test/Build Signals
- `#if defined(HAVE_GFC_REAL_4)` marks this as the single-precision specialization included only when the corresponding kind is enabled.
- The wrapper’s runtime CPU dispatch means tests can exercise different implementations without changing the exported API.
- Visible negative-path signals include `runtime_error` for inner-dimension mismatches and destination extent mismatches when bounds checking is enabled.
- Relevant coverage inferred from the code includes:
  - matrix-matrix, matrix-vector, and vector-matrix forms
  - contiguous versus strided/transposed descriptors
  - BLAS-triggering large workloads and non-BLAS small workloads
  - Intel and AMD optimized dispatch targets versus vanilla fallback
  - builds with and without AVX-family feature macros
