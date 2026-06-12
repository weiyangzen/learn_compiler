# Research: sources/gcc/libgfortran/generated/matmul_c4.c

## Purpose

This generated source implements libgfortran’s `MATMUL` intrinsic for `GFC_COMPLEX_4`, the single-precision complex runtime type guarded by `HAVE_GFC_COMPLEX_4`. It computes products for rank-1/rank-2 operand combinations, allocates or validates the destination descriptor, and chooses the best available execution strategy from BLAS, CPU-specific kernels, or scalar fallback loops.

## Important APIs/Data Structures

- `void matmul_c4(gfc_array_c4 *retarray, gfc_array_c4 *a, gfc_array_c4 *b, int try_blas, int blas_limit, blas_call gemm)`: public entry point.
- `gfc_array_c4`: libgfortran descriptor describing shape, rank, strides, and backing storage.
- `GFC_COMPLEX_4`: computation type used for matrix elements, accumulators, and the `one`/`zero` BLAS scalars.
- `blas_call`: callback type for complex-4 GEMM dispatch from the front end.
- Descriptor/runtime macros and helpers: `GFC_DESCRIPTOR_*`, `GFC_DIMENSION_SET`, `size0`, `xmallocarray`, `runtime_error`, `compile_options.bounds_check`.
- Architecture-specific helpers compiled into this file: `matmul_c4_avx`, `matmul_c4_avx2`, `matmul_c4_avx512f`, `matmul_c4_avx128_fma3`, `matmul_c4_avx128_fma4`, `matmul_c4_vanilla`.

## Control Flow

`matmul_c4` begins with a one-time CPU dispatch. A static cached function pointer is filled on first use via relaxed atomics. Intel builds prefer AVX-512F, then AVX2+FMA, then AVX; AMD builds can prefer AVX128 FMA3 or FMA4 helpers when present. If none apply, execution stays on the vanilla implementation.

All implementations share the same high-level setup:

- Require that at least one operand is rank 2.
- Reinterpret rank-1 `a` as a row matrix and rank-1 `b` as a column matrix.
- If `retarray->base_addr` is null, synthesize the destination bounds and allocate storage.
- If the destination already exists and bounds checking is enabled, verify its extents against the implied MATMUL result.
- Derive `xcount`, `ycount`, `count`, and each operand/result stride, then fail with `runtime_error` if the inner dimensions disagree.

After setup, the implementation selects among four main execution styles:

- BLAS GEMM: enabled when `try_blas` is nonzero, contiguity requirements are met, and the problem volume exceeds `blas_limit^3`. Transpose flags are inferred from stride orientation unless conjugation flags are forced via `try_blas` bit 1 for `a` or bit 2 for `b`.
- Blocked internal kernel: for fully favorable contiguous layouts (`rxstride == 1`, `axstride == 1`, `bxstride == 1`, `b` rank 2), it runs a hand-tuned blocked GEMM derived from netlib. The code zeroes `c`, packs slices of `a` into a `t1` workspace, and updates `4x4` tiles inside `512/256/256` block nests.
- Contiguous scalar loops: for layouts where `a` is contiguous across the reduction dimension and `b` is contiguous across rows, compute each element with a local accumulator and a simpler loop nest.
- Generic scalar fallback: either zero-and-accumulate directly into `dest` when `axstride < aystride`, or compute one output element at a time with a private sum otherwise.

If AVX-family code is not compiled in, the alternate `#else` branch exports only the vanilla `matmul_c4` body with the same MATMUL semantics.

## Dependencies

- `libgfortran.h` for the descriptor ABI, allocation helpers, runtime diagnostics, and symbol-export macros.
- `assert.h` for rank invariants and `string.h` from the generated template context.
- C runtime allocation via `malloc`/`free` in the blocked kernel.
- GCC builtins for atomic function-pointer caching and runtime CPU feature probing.
- Optional BLAS GEMM provider passed in through the `gemm` callback.

## Integration Points

- Serves the GNU Fortran runtime whenever lowered code performs `MATMUL` on the complex kind mapped to `GFC_COMPLEX_4`.
- Relies on front-end or surrounding runtime code to supply valid array descriptors and, when enabled, an appropriate BLAS callback plus threshold.
- Uses libgfortran’s exported symbol conventions through `export_proto(matmul_c4)`.
- Shares a generator-driven structure with `matmul_c8.c`, `matmul_c17.c`, and other type-specialized MATMUL sources, so cross-kind behavior is expected to stay aligned.

## Risks

- Generated duplication means local edits can drift from sibling files unless the source template is updated.
- Fast-path selection depends heavily on stride metadata; incorrect descriptor layout can produce wrong transpose handling or bypass expected kernels.
- The blocked kernel’s manual packing logic and tile-edge cleanup code are dense and performance-driven, making regressions easy to introduce and hard to inspect.
- Temporary workspace allocation uses `malloc` without explicit recovery logic in this function.
- Behavior and performance vary by compile flags, CPU vendor detection, and the availability of BLAS, so coverage from one environment does not guarantee the others.

## Test/Build Signals

- Built only under `#if defined(HAVE_GFC_COMPLEX_4)`.
- Optimized entry points are conditionally present behind `HAVE_AVX`, `HAVE_AVX2`, `HAVE_AVX512F`, `HAVE_FMA3`, `HAVE_FMA4`, and `HAVE_AVX128`.
- Observable runtime failure signals come from bounds-check mismatches and incompatible inner dimensions.
- The exported symbol and internal prototype macros indicate linkage into libgfortran’s runtime interface.
- Useful validation signals include exercising rank-1/rank-2 combinations, transposed-stride descriptors, BLAS-enabled large matrices, and non-contiguous fallback layouts.
