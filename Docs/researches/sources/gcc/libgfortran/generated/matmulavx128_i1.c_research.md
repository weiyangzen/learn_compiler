# Research: sources/gcc/libgfortran/generated/matmulavx128_i1.c

## Purpose
This generated libgfortran source provides AVX128-specialized implementations of the Fortran `MATMUL` intrinsic for `GFC_INTEGER_1` arrays. It exports two CPU-targeted entry points, `matmul_i1_avx128_fma3` and `matmul_i1_avx128_fma4`, so runtime dispatch can select an implementation compiled for AVX128 plus either FMA3 or FMA4.

## Important APIs and Data Structures
- `gfc_array_i1 *retarray`, `*a`, `*b`: Fortran array descriptors carrying base address, rank, extents, and strides.
- `blas_call`: Function-pointer typedef for a BLAS-like GEMM routine receiving transpose flags, dimensions, scalar coefficients, source buffers, and leading dimensions.
- Descriptor macros from `libgfortran.h`: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DIMENSION_SET`.
- Runtime helpers: `xmallocarray` for result allocation, `runtime_error` for shape/bounds failures, `compile_options.bounds_check` for optional validation, `internal_proto` for symbol registration, and `__attribute__((__target__(...)))` for CPU-specific code generation.
- Local control variables: `rxstride`, `rystride`, `axstride`, `aystride`, `bxstride`, `bystride`, `xcount`, `ycount`, `count`.
- Tuned-kernel temporaries: packed buffer `t1`, blocked-loop bounds (`ii`, `jj`, `ll`, `isec`, `jsec`, `lsec`), and 16 scalar accumulators `f11` through `f44`.

## Control Flow
The file is enclosed by `#if defined(HAVE_GFC_INTEGER_1)`, then conditionally emits an FMA3 version under `HAVE_AVX && HAVE_FMA3 && HAVE_AVX128` and an FMA4 version under `HAVE_AVX && HAVE_FMA4 && HAVE_AVX128`. Both functions have the same algorithm.

Each entry point:
1. Asserts that at least one operand is rank 2.
2. Allocates `retarray` if `base_addr` is null, deriving result rank/shape from whether `a` or `b` is rank 1.
3. If the destination already exists and bounds checking is enabled, validates the destination extents against the implied matrix product shape.
4. Normalizes output strides. Rank-1 results use the same stride in both logical directions so later code can treat them as row or column output.
5. Normalizes operand interpretation:
   - Rank-1 `a` is treated as `[1,count]`.
   - Rank-1 `b` is treated as `[count,1]`.
   - Mismatched inner extents raise `runtime_error`.
6. Attempts a BLAS handoff when strides are favorable and `xcount * ycount * count` exceeds `blas_limit^3`. The routine computes transpose flags from stride layout unless `try_blas` requests conjugating behavior through bits `2` or `4`.
7. If BLAS is skipped, checks for a tuned path requiring `rxstride == 1`, `axstride == 1`, `bxstride == 1`, and rank-2 `b`. This path:
   - Zeroes the result.
   - Returns early on any zero dimension.
   - Allocates a temporary packed panel `t1`, capped to `65536` elements.
   - Processes blocks of `j` by 512, `l` by 256, and `i` by 256.
   - Packs tiles from `a` into `t1`.
   - Updates `c` with a 4x4 unrolled micro-kernel using the `f11`...`f44` accumulators.
   - Handles tail rows, columns, and depth with cleanup loops.
8. If the tuned path is unavailable, falls through to scalar fallback branches:
   - Fast contiguous-dot-product path for `rxstride == 1 && aystride == 1 && bxstride == 1`.
   - Specialized rank-1-`a` path.
   - Accumulating loop order when `axstride < aystride`.
   - Fully generic triple loop otherwise.

## Dependencies
- Direct includes: `libgfortran.h`, `<string.h>`, `<assert.h>`.
- Standard allocation functions: `malloc` and `free` in the tuned kernel.
- Build-time feature macros: `HAVE_GFC_INTEGER_1`, `HAVE_AVX`, `HAVE_FMA3`, `HAVE_FMA4`, `HAVE_AVX128`.
- The comments state the tuned kernel was derived from a translated BLAS-style implementation and modified for `matmul.m4`, so this file depends on generator-driven duplication rather than hand-maintained per-type logic.

## Integration Points
- Called from libgfortran MATMUL dispatch for 1-byte integer arrays when the runtime selects an AVX128 target variant.
- Accepts an optional front-end supplied GEMM pointer for large problems, making BLAS offload a first-class integration path rather than a separate wrapper layer.
- Uses libgfortran descriptor conventions, so it integrates tightly with Fortran assumed-shape/allocatable array handling and runtime bounds-check policy.
- The duplicated FMA3/FMA4 exports suggest an outer CPU capability dispatcher elsewhere chooses the concrete symbol.

## Risks
- The file is generated and duplicated across FMA3/FMA4, so any bug fix must be applied in the generator source rather than only here.
- `malloc` for `t1` is not checked locally for failure; behavior therefore depends on surrounding runtime/library guarantees.
- Arithmetic is performed in `GFC_INTEGER_1`, so repeated multiply-adds can overflow the element type with wraparound or implementation-defined signed overflow behavior depending on how `GFC_INTEGER_1` is defined.
- The BLAS call interface is shape- and ABI-sensitive; wrong transpose inference or an incompatible GEMM backend would silently corrupt results.
- The `t1_dim` cap at `65536` is performance-oriented and assumes the blocked indexing remains safe for all participating stride combinations.
- The optimized path excludes rank-1 `b`, so vector-times-matrix and matrix-times-vector cases rely on simpler loops and may perform very differently.

## Test and Build Signals
- Successful compilation depends on the integer-1 descriptor type and AVX/FMA feature macros being enabled; otherwise the file contributes no symbols for that variant.
- `assert` checks the rank precondition in debug/assert-enabled builds.
- `runtime_error` messages provide direct signals for destination shape mismatches and incompatible inner extents.
- Early returns for zero-sized dimensions indicate explicit handling of degenerate matrix products.
- There are no local unit tests or self-checks in the file; confidence comes from libgfortran integration tests and from whether both targeted symbols build cleanly under the expected feature matrix.
