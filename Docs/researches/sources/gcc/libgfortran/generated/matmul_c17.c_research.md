# Research: sources/gcc/libgfortran/generated/matmul_c17.c

## Purpose

This generated libgfortran source implements the Fortran `MATMUL` intrinsic for `GFC_COMPLEX_17`, the runtime complex type selected when `HAVE_GFC_COMPLEX_17` is available. It handles matrix-matrix, vector-matrix, and matrix-vector products, allocates the result descriptor when needed, validates shape compatibility, and chooses between BLAS, CPU-specific kernels, and scalar fallback code.

## Important APIs/Data Structures

- `void matmul_c17(gfc_array_c17 *retarray, gfc_array_c17 *a, gfc_array_c17 *b, int try_blas, int blas_limit, blas_call gemm)`: exported entry point used by libgfortran callers.
- `gfc_array_c17`: Fortran array descriptor carrying `base_addr`, `offset`, rank metadata, extents, and strides.
- `GFC_COMPLEX_17`: element type for all arithmetic, temporary accumulators, and BLAS parameters in this unit.
- Descriptor macros from `libgfortran.h`: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`, `size0`.
- Runtime helpers: `xmallocarray` for result allocation, `runtime_error` for bounds and shape failures, `compile_options.bounds_check` for optional descriptor validation.
- `blas_call`: function-pointer typedef matching the complex-17 GEMM ABI expected from the front end.
- CPU-dispatched implementations: `matmul_c17_avx`, `matmul_c17_avx2`, `matmul_c17_avx512f`, `matmul_c17_avx128_fma3`, `matmul_c17_avx128_fma4`, and `matmul_c17_vanilla`.

## Control Flow

The entry point lazily selects one implementation variant and caches it in a static function pointer using relaxed atomic load/store. On Intel CPUs it prefers AVX-512F, then AVX2+FMA, then AVX; on AMD CPUs it prefers AVX128 FMA3 or FMA4 variants when those build flags exist; otherwise it falls back to the vanilla implementation.

Each implementation follows the same setup path:

- Assert that at least one input has rank 2.
- Treat rank-1 `a` as a `1 x count` row matrix and rank-1 `b` as a `count x 1` column matrix.
- Allocate `retarray` if `base_addr` is null, deriving result extents from the operand descriptors.
- If bounds checking is enabled and the destination already exists, verify result extents against the implied MATMUL shape.
- Compute descriptor strides and extents, then reject mismatched inner dimensions with `runtime_error`.

The execution path then branches:

- BLAS path: if `try_blas` is set, the destination is contiguous in the x dimension, both operands have at least one contiguous axis, and `xcount * ycount * count > blas_limit^3`, call `gemm`. `try_blas & 2` and `try_blas & 4` force conjugate-transpose flags `"C"` for `a` or `b`; otherwise transpose flags are inferred from stride orientation.
- Tuned internal kernel: when `rxstride == 1`, `axstride == 1`, `bxstride == 1`, and `b` is rank 2, run a blocked GEMM-style kernel derived from netlib. It zeroes `c`, packs strips of `a` into a temporary `t1` buffer, then updates `4x4` tiles over `j`, `l`, and `i` blocks sized around `512 x 256 x 256`.
- Contiguous scalar kernels: if `a` and `b` expose favorable contiguous layouts, use simpler nested loops with a local scalar accumulator `s`.
- Generic fallback: choose loop ordering based on `axstride < aystride`. The transposed-friendly branch zeroes `dest` first and accumulates directly into it; the other branch computes each output element with a private accumulator and stores once.

If the translation unit is built without AVX-family support, the file exports only the scalar `matmul_c17` implementation with the same setup and fallback logic but without CPU dispatch.

## Dependencies

- Internal headers: `libgfortran.h` for descriptor definitions, compile options, allocation helpers, and export/internal prototype macros.
- Standard headers: `assert.h` for invariant checks and `string.h`, which is included by the generator template even though this unit’s main logic is arithmetic-focused.
- Runtime/compiler builtins: `malloc`, `free`, `__atomic_load_n`, `__atomic_store_n`, `__builtin_cpu_is`, `__builtin_cpu_supports`.
- Optional external integration: a front-end-supplied BLAS GEMM callback compatible with `GFC_COMPLEX_17`.

## Integration Points

- Called from the GNU Fortran runtime when lowered Fortran code evaluates `MATMUL` over the complex-17 kind.
- Shares the descriptor ABI used throughout libgfortran, so callers must populate rank, extent, and stride metadata correctly.
- Cooperates with front-end BLAS plumbing through the `try_blas`, `blas_limit`, and `gemm` parameters.
- Depends on generated companion routines such as the AVX128 FMA variants being provided elsewhere in the build when their guards are enabled.

## Risks

- This is generated, duplicated logic; behavioral fixes must usually be applied in the generator/template rather than editing one emitted file.
- Correctness depends on descriptor stride/orientation interpretation. A bad descriptor can send execution into a transpose-sensitive fast path or produce incorrect BLAS transpose flags.
- The blocked kernel allocates a temporary buffer with raw `malloc` and caps it at `65536` elements without explicit null checking, so allocator failure handling relies on broader runtime assumptions.
- CPU dispatch is x86-centric and gated by build macros; misconfigured feature detection can silently leave performance on the vanilla path.
- The use of `const int` for BLAS dimensions and leading dimensions narrows `index_type`, which can matter on very large shapes if higher layers do not constrain sizes first.

## Test/Build Signals

- The entire file is compiled only when `HAVE_GFC_COMPLEX_17` is defined.
- Additional code generation depends on `HAVE_AVX`, `HAVE_AVX2`, `HAVE_AVX512F`, `HAVE_FMA3`, `HAVE_FMA4`, and `HAVE_AVX128`.
- Presence of `export_proto(matmul_c17)` and `internal_proto(...)` indicates this unit is part of libgfortran’s exported/runtime symbol set.
- Runtime checks provide observable failure signals for mismatched result extents or incompatible inner dimensions.
- Performance-sensitive behavior is build- and machine-dependent: tests that only run on non-x86 or without BLAS will exercise different code than optimized x86+BLAS builds.
