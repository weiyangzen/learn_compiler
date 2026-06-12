# Research: sources/gcc/libgfortran/generated/matmulavx128_c8.c

## Purpose
This generated source contains AVX128 MATMUL worker kernels for `COMPLEX(8)` in libgfortran. It specializes complex single-width double-word multiplication for AVX128-capable targets, with separate implementations compiled for FMA3 and FMA4.

## Important APIs/data structures
- `matmul_c8_avx128_fma3(...)`: AVX/FMA3 complex-8 kernel.
- `matmul_c8_avx128_fma4(...)`: AVX/FMA4 complex-8 kernel.
- `gfc_array_c8`: runtime descriptor for `COMPLEX(8)` arrays.
- `blas_call`: callback type for complex-8 BLAS GEMM.
- Shared descriptor/runtime helpers from `libgfortran.h`.
- Internal blocked-kernel state including `t1`, tile extents (`isec`, `jsec`, `lsec`), and explicit accumulators for `4x4` update blocks.

## Control flow
Each entry point performs the same generated sequence: validate ranks, allocate or validate the result descriptor, normalize rank-1 operands to matrix form, derive strides/extents, and reject mismatched inner dimensions. The code then tests whether BLAS can be used based on stride contiguity and the `blas_limit` size heuristic.

If BLAS is used, transpose/conjugate mode is derived from descriptor strides plus `try_blas` flag overrides. Otherwise, the function selects an internal kernel based on layout. The preferred path is the packed blocked algorithm for unit leading strides and rank-2 `B`, which allocates a scratch buffer, packs panels of `A`, computes `4x4` tiles of `C`, frees the scratch space, and returns. Remaining branches implement simpler contiguous dot-product loops, a rank-1 left-operand case, a zero-initialize/accumulate traversal for certain stride orderings, and a final general fallback.

## Dependencies
- `libgfortran.h`, `<string.h>`, `<assert.h>`.
- Feature macros `HAVE_GFC_COMPLEX_8`, `HAVE_AVX`, `HAVE_AVX128`, and `HAVE_FMA3` or `HAVE_FMA4`.
- Optional external BLAS callback supplied by the front end/runtime caller.

## Integration points
- Acts as the `COMPLEX(8)` AVX128 specialization in the generated MATMUL implementation set.
- Integrates with BLAS providers through the `gemm` callback while preserving libgfortran descriptor semantics.
- Expected to be invoked by higher-level dispatch code rather than directly by user code.

## Risks
- The file is generated and duplicated across instruction-set variants, so direct edits are brittle.
- Scratch-buffer allocation and manual packed indexing make the fast path error-prone if the generator changes.
- Performance is highly shape- and stride-dependent; callers may see abrupt transitions between BLAS, packed-kernel, and scalar fallback behavior.
- Complex conjugation behavior hinges on `try_blas` flag interpretation, which couples this file to front-end lowering conventions.

## Test/build signals
- Compiled only when `HAVE_GFC_COMPLEX_8` support is enabled.
- Feature-macro gating determines whether FMA3 and/or FMA4 symbols exist in the build.
- Runtime evidence of correct integration includes automatic result allocation, `runtime_error` on extent mismatches, and correct early exit from the packed kernel after `free(t1)`.
