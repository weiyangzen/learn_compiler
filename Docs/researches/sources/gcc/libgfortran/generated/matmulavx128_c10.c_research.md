# Research: sources/gcc/libgfortran/generated/matmulavx128_c10.c

## Purpose
This generated source provides AVX128-specialized implementations of the Fortran `MATMUL` intrinsic for `COMPLEX(10)` values in libgfortran. Unlike the generic real-8 file, it does not expose a public dispatcher; it contributes the AMD-targeted FMA3 and FMA4 worker kernels that other runtime logic can call directly.

## Important APIs/data structures
- `matmul_c10_avx128_fma3(...)`: AVX128 + FMA3 specialized kernel declared with `__target__("avx,fma")`.
- `matmul_c10_avx128_fma4(...)`: AVX128 + FMA4 specialized kernel declared with `__target__("avx,fma4")`.
- `gfc_array_c10`: descriptor type for `COMPLEX(10)` arrays.
- `blas_call`: typed GEMM callback signature for complex-10 BLAS interop.
- Runtime macros/helpers: `GFC_DESCRIPTOR_*`, `GFC_DIMENSION_SET`, `xmallocarray`, `size0`, `runtime_error`, `internal_proto`.
- Temporary blocked-kernel state: packed buffer `t1`, tile counters `isec/jsec/lsec`, and unrolled accumulators `f11..f44`.

## Control flow
Both exported functions contain effectively the same algorithm; the only substantive difference is the target attribute selecting the allowed instruction set. Each entry point normalizes operand ranks, allocates the result descriptor if needed, and verifies output extents when bounds checking is enabled.

The kernel then derives working strides/extents, validates that the shared dimension of `A` and `B` matches, and attempts a BLAS call when the layouts are sufficiently contiguous and the cubic size threshold exceeds `blas_limit`. Complex transpose flags also honor `try_blas & 2` and `try_blas & 4`, switching BLAS operands to conjugate-transpose mode (`"C"`) when requested.

If BLAS is not used, the code prefers a tuned packed kernel when result, `A`, and `B` all have unit first-dimension stride and `B` is rank 2. That path allocates `t1`, repacks `A` into 256-wide panels, computes `4x4` output tiles with scalar complex accumulators, handles tail rows/columns explicitly, frees `t1`, and returns early. Remaining branches implement simpler inner-product loops for transpose-friendly layouts, rank-1 left operands, zero-and-accumulate traversal, and a final general fallback.

## Dependencies
- `libgfortran.h`, `<string.h>`, and `<assert.h>`.
- Feature guards: `HAVE_GFC_COMPLEX_10`, plus `HAVE_AVX`, `HAVE_AVX128`, and either `HAVE_FMA3` or `HAVE_FMA4`.
- Front-end supplied BLAS callback compatible with the complex-10 signature.

## Integration points
- Intended to be called by higher-level libgfortran MATMUL dispatch logic for AMD-style AVX128 builds.
- Shares the generated algorithm template and descriptor protocol with other typed MATMUL kernels, so callers can treat it as one specialization in a larger family.
- The BLAS callback path integrates this specialization with external GEMM libraries while preserving Fortran descriptor semantics and conjugation flags.

## Risks
- The source duplicates the full kernel twice for FMA3 and FMA4, which increases maintenance risk and code size.
- `COMPLEX(10)` is a less common type, so regressions may be harder to detect than for standard single/double complex paths.
- The packed-kernel `malloc` for `t1` has no local recovery branch on allocation failure.
- Since the math is scalar C over complex values rather than explicit vector intrinsics, the performance benefit depends on compiler code generation honoring the target attributes.
- Conjugate BLAS mode is driven by flag bits in `try_blas`; incorrect caller usage would change mathematical semantics.

## Test/build signals
- The file is compiled only when `HAVE_GFC_COMPLEX_10` is enabled.
- Separate FMA3 and FMA4 entry points are present only under their respective feature macros, so symbol availability depends on the build target.
- Successful integration signals include correct bounds-check exceptions, early return through BLAS on large contiguous problems, and execution of the packed-kernel path when all leading strides are 1.
