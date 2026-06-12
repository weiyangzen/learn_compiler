# Research: sources/gcc/libgfortran/generated/matmulavx128_c4.c

## Purpose
This file implements AVX128-specialized `MATMUL` kernels for `COMPLEX(4)` operands in libgfortran. It provides the lower-precision complex counterpart to the other AVX128 generated MATMUL workers, with separate builds for FMA3 and FMA4 targets.

## Important APIs/data structures
- `matmul_c4_avx128_fma3(...)` and `matmul_c4_avx128_fma4(...)`: specialized worker entry points.
- `gfc_array_c4`: Fortran descriptor for single-precision complex arrays.
- `blas_call`: complex-4 GEMM callback signature.
- Common runtime interfaces from `libgfortran.h`: descriptor queries, result-dimension setters, allocation helpers, and bounds/runtime error support.
- Packed-kernel scratch structures: heap-allocated `t1`, 256-wide block controls, and unrolled complex accumulation locals.

## Control flow
The FMA3 and FMA4 functions are structurally identical except for their target attributes. Each starts by preparing/validating the result descriptor and converting rank-1 inputs into implicit matrix shapes. The shared inner extent is checked before any multiplication proceeds.

The next decision is whether to call BLAS. BLAS is used only when the result and operands are laid out with compatible unit strides and the operation size exceeds the cubic `blas_limit` heuristic. Complex callers can request conjugate-transpose behavior for `A` and/or `B` through `try_blas` flag bits.

Without BLAS, the code first attempts the blocked contiguous kernel. That path packs slices of `A` into `t1`, iterates over `256 x 256` panels, updates `4x4` result tiles, handles remainder rows and columns, frees `t1`, and returns immediately. If the layout is less favorable, the function falls back through simpler dot-product-oriented branches and finally a general scalar triple-loop formulation.

## Dependencies
- `libgfortran.h`, `<string.h>`, `<assert.h>`.
- Conditional compilation via `HAVE_GFC_COMPLEX_4`, `HAVE_AVX`, `HAVE_AVX128`, `HAVE_FMA3`, and `HAVE_FMA4`.
- External BLAS callback support for large contiguous problems.

## Integration points
- Serves as one specialization within libgfortran’s generated MATMUL runtime family.
- Likely selected by higher-level architecture dispatch code in other generated files when `COMPLEX(4)` MATMUL is lowered for AMD AVX128-capable targets.
- Shares behavior contracts with the generic runtime around descriptor ownership, bounds checking, and BLAS interoperability.

## Risks
- Single-precision complex paths often stress performance heuristics differently from higher-precision kernels; the fixed blocking values may not be optimal on all CPUs.
- Code duplication between FMA3 and FMA4 variants increases maintenance burden.
- The scratch-buffer path assumes `malloc` succeeds and uses dense index arithmetic that is hard to audit manually.
- Semantics depend on correct interpretation of rank-1 arrays as matrices; mistakes there would affect vector-matrix products disproportionately.

## Test/build signals
- The file only contributes code when `HAVE_GFC_COMPLEX_4` is enabled.
- Presence of both FMA3 and FMA4 symbols indicates target-specific multiversion compilation.
- Observability comes from shape-check failures, BLAS delegation on large aligned inputs, and packed-kernel execution when all leading strides are contiguous.
