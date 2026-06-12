# Research: sources/gcc/libgfortran/generated/matmulavx128_r4.c

## Purpose
This file implements the libgfortran `MATMUL` runtime for `REAL(4)` operands under the AVX128 preference path. It supplies specialized single-precision kernels that can either hand off to BLAS or execute an in-runtime blocked multiply.

## Important APIs/Data Structures
- `matmul_r4_avx128_fma3` and `matmul_r4_avx128_fma4`.
- `gfc_array_r4` descriptors for result and operand arrays.
- `blas_call gemm`, which abstracts a `sgemm`-style callback supplied by the front-end.
- Libgfortran descriptor and allocation helpers: `GFC_DESCRIPTOR_*`, `GFC_DIMENSION_SET`, `xmallocarray`, `size0`.

## Control Flow
- Confirms that the operands fit the supported rank-1/rank-2 `MATMUL` contract, then allocates `retarray` when its base is null.
- Performs optional bounds checks against an already-allocated result descriptor.
- Converts rank-1 arguments into implicit row or column matrices and derives the effective matrix dimensions and strides.
- Uses the BLAS callback for large contiguous-enough cases, deriving `transa`/`transb` from physical storage order and `try_blas` flags.
- If BLAS is skipped, it prefers a blocked contiguous kernel with a packed scratch buffer and 4x4 accumulation pattern; otherwise it falls through to progressively more general scalar loop nests based on stride properties.

## Dependencies
- `libgfortran.h`, `<string.h>`, and `<assert.h>`.
- Runtime helpers `runtime_error`, `xmallocarray`, and the libc `malloc`/`free` pair used by the packed kernel.

## Integration Points
- Serves compiler-generated calls implementing Fortran `MATMUL` on `REAL(4)`.
- The BLAS indirection lets the front-end choose external acceleration without hard-linking the runtime to a specific BLAS.
- Mirrors the generated `REAL(8)` and `REAL(17)` variants, so behavioral changes must usually stay template-consistent across all kinds.

## Risks
- The performance-sensitive blocked kernel is duplicated generated code, which raises maintenance risk if the template changes incorrectly.
- Temporary buffer sizing is heuristic and bounded; wrong stride assumptions would hurt correctness or performance.
- Existing result shape mismatches are only trapped when bounds checking is enabled.
- Architecture specialization depends on AVX/FMA availability; unsupported targets silently fall back to other runtime objects, not this one.

## Test/Build Signals
- Build guards: `HAVE_GFC_REAL_4`, with AVX128-specialized functions gated by `HAVE_AVX`, `HAVE_AVX128`, and `HAVE_FMA3` or `HAVE_FMA4`.
- No file-local tests are embedded; expected validation comes from libgfortran `MATMUL` regression tests and target-specific build success.
