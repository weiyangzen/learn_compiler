# Research: sources/gcc/libgfortran/generated/matmulavx128_i4.c

## Purpose
This file is the generated AVX128 `MATMUL` implementation for `GFC_INTEGER_4` operands and results. It provides two otherwise identical specialized entry points, `matmul_i4_avx128_fma3` and `matmul_i4_avx128_fma4`, for libgfortran’s CPU-aware runtime dispatch.

## Important APIs and Data Structures
- `gfc_array_i4`: descriptor type carrying rank, extents, strides, and base address for 32-bit integer arrays.
- `blas_call`: type-specialized GEMM callback accepting `GFC_INTEGER_4` scalars and buffers.
- Descriptor helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`.
- Runtime support: `xmallocarray`, `runtime_error`, `compile_options.bounds_check`, `internal_proto`.
- Tuned-kernel working state: packed `t1` buffer, stride-derived `a_dim1`, `b_dim1`, `c_dim1`, and 16 scalar accumulators `f11`..`f44`.

## Control Flow
Compilation is first gated by `HAVE_GFC_INTEGER_4`. Within that, the source emits one function for AVX128+FMA3 and one for AVX128+FMA4.

For either exported function, the flow is:
1. Assert that the call shape is legal for MATMUL: at least one operand must be rank 2.
2. Allocate the result descriptor if necessary, setting either one or two dimensions depending on whether one operand is rank 1.
3. If the result already exists and bounds checking is active, compare destination extents to the extents implied by `a` and `b`.
4. Normalize strides for result, `a`, and `b`, and derive `xcount`, `ycount`, and `count`.
5. Reject incompatible inner extents.
6. Consider BLAS offload if layout is suitable and the operation size exceeds `blas_limit^3`.
7. Otherwise, choose between:
   - A tuned packed/blocking kernel for the contiguous matrix-matrix case (`rxstride == 1`, `axstride == 1`, `bxstride == 1`, rank-2 `b`).
   - A fast scalar dot-product path when `aystride == 1` and `bxstride == 1`.
   - A dedicated vector-times-matrix path when `a` is rank 1.
   - An accumulation-oriented loop order when `axstride < aystride`.
   - A generic triple loop.

The tuned kernel zeroes the output first, exits on zero dimensions, packs `a` into `t1`, then computes 4x4 micro-tiles with explicit cleanup for leftover rows, columns, and reduction depth.

## Dependencies
- Direct headers: `libgfortran.h`, `<string.h>`, `<assert.h>`.
- Uses `malloc`/`free` for the packing buffer.
- Requires type and instruction-set feature macros at compile time.
- The comments identify the optimized kernel as generated/translated code derived from a BLAS-style implementation and adjusted for `matmul.m4`.

## Integration Points
- Consumed by libgfortran when Fortran code evaluates `MATMUL` on 4-byte integer arrays and the runtime selects an AVX128-capable implementation.
- Accepts a front-end-provided BLAS callback, making external GEMM libraries part of the execution path for sufficiently large matrices.
- Integrates directly with Fortran descriptor semantics, including allocatable result creation and optional bounds checking.
- The paired FMA3/FMA4 exports are designed for integration with runtime CPU capability detection outside this file.

## Risks
- Integer accumulation may overflow `GFC_INTEGER_4` for large values or long reduction lengths.
- The file is mechanically duplicated across FMA variants and sibling element types, increasing template-drift risk.
- `malloc` failure for the packed buffer is not handled explicitly in the function body.
- Performance behavior depends heavily on stride layout; non-contiguous descriptors bypass the tuned kernel.
- The BLAS path relies on correct transpose and leading-dimension inference from descriptor strides.

## Test and Build Signals
- Build presence depends on `HAVE_GFC_INTEGER_4` and the AVX/FMA feature guards.
- The function contains assertion-based structural checking and runtime shape diagnostics.
- The result initialization and early return on zero extents show explicit support for empty products.
- There are no embedded tests, so relevant signals are successful compilation of the generated target variants and external libgfortran regression results for integer-4 MATMUL.
