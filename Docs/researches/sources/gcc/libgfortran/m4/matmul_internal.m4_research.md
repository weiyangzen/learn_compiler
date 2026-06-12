# Research: sources/gcc/libgfortran/m4/matmul_internal.m4

## Purpose
- Contains the shared implementation body for typed `MATMUL` kernels, including descriptor setup, BLAS handoff, and manual multiplication fallbacks.

## Important APIs/Data Structures
- Uses Fortran array descriptors, per-dimension strides/extents, optional `blas_call gemm`, and stack/local temporaries for blocked kernels.
- Handles rank-1 and rank-2 arguments through descriptor rank checks and shape reconstruction with `GFC_DIMENSION_SET`.
- Pulls in optional handwritten assembly fragments via `sinclude(matmul_asm_<rtype>.m4)`.

## Control Flow
- Allocates or validates the destination descriptor shape, then derives source and destination strides for all rank combinations.
- If BLAS is allowed and the layout is favorable, it computes `m`, `n`, `k`, transpose flags, and delegates to `gemm`.
- Otherwise it tries optimized dense-layout kernels and finally falls back to nested loops that compute each output element explicitly.

## Dependencies
- Depends on the descriptor ABI from `libgfortran.h`, optional assembly includes, `xmallocarray`, `runtime_error`, and caller-supplied type macros from `matmul.m4`.
- Assumes `assert.h` is already visible from the including template.

## Integration Points
- Included verbatim into all `matmul` variants, including CPU-specialized wrappers and the plain fallback.
- Links libgfortran descriptor semantics to external BLAS libraries when the caller passes a valid `gemm` pointer.

## Risks
- This file mixes shape validation, BLAS interoperability, optional assembly hooks, heap temporaries, and scalar fallback logic, so regressions can hide in many branches.
- The BLAS path assumes compatible column-major stride conditions; a wrong transposition decision would produce numerically valid but incorrect results.
- Rank-1 special cases are handled by zeroing absent strides and synthetic extents, which is compact but easy to break.

## Test/Build Signals
- There are many explicit runtime shape diagnostics for incorrect extents, providing strong negative-test hooks.
- Performance-sensitive branches such as BLAS and dense contiguous kernels need build/test coverage on multiple layouts to ensure fallback parity.
