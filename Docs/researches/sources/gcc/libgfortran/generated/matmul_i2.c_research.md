# Research: sources/gcc/libgfortran/generated/matmul_i2.c

## Purpose

This generated libgfortran runtime source implements the Fortran `MATMUL` intrinsic for unsigned 2-byte integer arrays (`GFC_UINTEGER_2`). It handles matrix-matrix, row-vector by matrix, and matrix by column-vector forms by normalizing rank-1 operands into degenerate 2D shapes. The file also embeds multiple CPU-targeted implementations and a runtime dispatcher so the same exported entrypoint can choose AVX, AVX2/FMA, AVX512F, AMD AVX128 FMA3/FMA4, or a vanilla fallback.

## Important APIs And Data Structures

- `void matmul_i2(gfc_array_m2 *retarray, gfc_array_m2 *a, gfc_array_m2 *b, int try_blas, int blas_limit, blas_call gemm)`: exported runtime entrypoint used by libgfortran callers.
- `blas_call`: function-pointer typedef matching the BLAS GEMM ABI used when `try_blas` allows delegation for large contiguous-enough multiplications.
- `gfc_array_m2`: libgfortran descriptor type for the unsigned 2-byte matrix/vector operands and result.
- Descriptor macros from `libgfortran.h`: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`.
- Runtime helpers: `xmallocarray` for result allocation, `runtime_error` for bounds and extent failures, `compile_options.bounds_check` for enabling descriptor validation.
- Internal implementations:
  - `matmul_i2_vanilla`
  - `matmul_i2_avx`
  - `matmul_i2_avx2`
  - `matmul_i2_avx512f`
  - AMD-specialized `matmul_i2_avx128_fma3` and `matmul_i2_avx128_fma4`
- Local optimization macros: `POW3`, `min`, `max`.
- Temporary packed buffer `t1` in the tuned kernel used to copy A tiles before blocked accumulation.

## Control Flow

The public `matmul_i2` function is a one-time runtime selector. It atomically loads a cached function pointer, defaults to `matmul_i2_vanilla`, then upgrades to a CPU-specific implementation using `__builtin_cpu_is` and `__builtin_cpu_supports`. The chosen function pointer is cached with relaxed atomics and invoked.

Each implementation follows the same high-level body:

1. Assert at least one operand is rank 2.
2. Materialize `retarray` if its `base_addr` is null by setting descriptor bounds from `a` and `b` extents and allocating storage.
3. If the caller supplied an existing result and bounds checking is enabled, validate result extents against the implied output shape.
4. Normalize result, left operand, and right operand strides and extents, including rank-1 special handling:
   - rank-1 `a` is treated as `[1,count]`
   - rank-1 `b` is treated as `[count,1]`
5. Reject mismatched shared dimension extents with `runtime_error`.
6. Choose one of several multiplication paths:
   - BLAS path: if `try_blas` is nonzero, strides are compatible, the cubic problem size exceeds `blas_limit^3`, and GEMM leading dimensions are positive.
   - Tuned blocked kernel: if result, A, and B all have unit x-stride and `b` is rank 2.
   - Fast contiguous dot-product kernel: if `rxstride == 1 && aystride == 1 && bxstride == 1`.
   - Rank-1-A specialized dot-product loop.
   - Loop order optimized for non-transposed A (`axstride < aystride`): zero destination, then accumulate `y/n/x`.
   - Generic fallback computing one output element at a time with local accumulator `s`.

The BLAS branch derives `transa` and `transb` from operand strides, unless the caller encoded conjugation-related overrides in `try_blas & 2` or `try_blas & 4`, and then calls the supplied `gemm`.

The tuned blocked kernel is the most complex path. It zeroes `c`, exits early on zero-sized dimensions, allocates `t1`, then iterates over `j` in tiles of 512, `l` in tiles of 256, and `i` in tiles of 256. It packs chunks of A into `t1`, performs an unrolled 4x4 accumulation, and handles edge remainders for incomplete tiles.

## Dependencies

- `libgfortran.h` for descriptor types, allocation helpers, runtime error support, compile options, and symbol export macros.
- Standard headers:
  - `<string.h>` is included but not materially used in the visible logic.
  - `<assert.h>` is used for precondition checks and BLAS pointer validation.
- Compiler/target feature support:
  - `HAVE_GFC_UINTEGER_2` gates the whole file.
  - `HAVE_AVX`, `HAVE_AVX2`, `HAVE_AVX512F`, `HAVE_FMA3`, `HAVE_FMA4`, `HAVE_AVX128` gate specialized implementations.
- GCC builtins and atomics:
  - `__builtin_cpu_is`
  - `__builtin_cpu_supports`
  - `__atomic_load_n`
  - `__atomic_store_n`

## Integration Points

- This file exports `matmul_i2`, which is the runtime hook the Fortran front end or surrounding libgfortran code uses for `MATMUL` on this element type.
- The front end can pass a BLAS-compatible `gemm` callback plus `try_blas` and `blas_limit` tuning parameters, so this runtime code cooperates with external BLAS integration rather than owning GEMM linkage directly.
- The file relies on generated type naming conventions shared across libgfortran’s intrinsic implementations, so neighboring generated `matmul_*` files likely provide the same contract for other scalar kinds.
- Descriptor allocation and bounds behavior integrate with the broader libgfortran array descriptor model rather than raw C buffers.

## Risks

- Arithmetic overflow is unchecked. Products and sums remain in `GFC_UINTEGER_2`, so wraparound is inherent for large values or large `count`.
- The file is generated and heavily duplicated across architecture variants; fixes must be reflected in the generator or equivalent sibling files to avoid divergence.
- The tuned kernel uses manual tile packing, 1-based adjusted indexing, and extensive unrolling. This is performance-oriented but brittle and difficult to audit for off-by-one or packing-size mistakes.
- The BLAS path depends on stride-derived leading dimensions and caller-supplied callback correctness. A mismatched callback ABI or invalid `try_blas` flags would fail outside this file’s direct control.
- CPU dispatch is described as “currently i386 only,” so portability assumptions are explicit even though the fallback body exists.
- The AMD-specific comment and symbol set suggest architecture-specific maintenance burden distinct from the Intel AVX ladder.

## Test/Build Signals

- Build-time feature macros indicate multiple compiled shapes depending on target support, so meaningful coverage requires builds both with and without AVX-family feature defines.
- Runtime signals:
  - bounds-check failures call `runtime_error`
  - shared-dimension mismatch calls `runtime_error`
  - zero-sized operands short-circuit after destination initialization in the tuned path
- The presence of a vanilla fallback means the file is expected to build even when no specialized ISA path is enabled.
- The atomic cached-dispatch pattern implies tests should exercise first-call selection and subsequent cached calls on supported CPUs.
- No standalone tests live in the file; validation signal comes from successful compilation under the libgfortran build and behavioral correctness when linked into the runtime.
