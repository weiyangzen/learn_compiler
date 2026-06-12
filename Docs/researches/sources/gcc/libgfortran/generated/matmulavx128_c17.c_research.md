# Research: sources/gcc/libgfortran/generated/matmulavx128_c17.c

## Purpose
This generated source provides AVX128 `MATMUL` implementations for `COMPLEX(17)` in libgfortran. It is a type-specialized runtime worker for extended-precision complex multiplication, offering separate FMA3 and FMA4 variants under architecture feature guards.

## Important APIs/data structures
- `matmul_c17_avx128_fma3(...)`: AVX128/FMA3 kernel.
- `matmul_c17_avx128_fma4(...)`: AVX128/FMA4 kernel.
- `gfc_array_c17`: descriptor type for `COMPLEX(17)` arrays.
- `blas_call`: function pointer for complex-17 BLAS GEMM interoperability.
- Shared descriptor/runtime interfaces: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `internal_proto`.
- Tiled-kernel scratch/storage locals: packed `t1`, blocking counters, and unrolled `f11..f44` accumulators.

## Control flow
Both specialized functions begin with the same descriptor setup sequence: assert valid ranks, allocate the destination when absent, and optionally enforce result-shape agreement when bounds checking is enabled. Rank-1 arguments are remapped to implicit row/column matrices so the later matrix kernel code can stay uniform.

The core execution path then checks inner-dimension compatibility and decides whether a BLAS call is legal and large enough to be worthwhile. As in other complex MATMUL generators, `try_blas` bits can force conjugate-transpose flags for either operand.

When BLAS is bypassed, the preferred path is the packed blocked kernel for contiguous leading dimensions and rank-2 `B`. That path builds a 256-column scratch panel of `A`, computes `4x4` tiles of `C` with explicit complex accumulators, handles fringe rows/columns, frees the scratch buffer, and returns. Fallback branches then cover transpose-like contiguous cases, rank-1 left operands, a zero-initialize-plus-accumulate traversal for favorable stride ordering, and the most general scalar inner-product loop.

## Dependencies
- `libgfortran.h`, `<string.h>`, `<assert.h>`.
- Feature macros `HAVE_GFC_COMPLEX_17`, `HAVE_AVX`, `HAVE_AVX128`, and either `HAVE_FMA3` or `HAVE_FMA4`.
- Optional external BLAS GEMM callback.

## Integration points
- Fits into libgfortran’s generated MATMUL family as the `COMPLEX(17)` AVX128 specialization.
- Expects callers elsewhere in the runtime to choose between FMA3/FMA4 and generic paths based on CPU and build configuration.
- Reuses the common Fortran descriptor ABI, making it interoperable with the same front-end lowering conventions as other intrinsic runtime helpers.

## Risks
- `COMPLEX(17)` support is niche and platform-sensitive, so build and test coverage may be relatively weak.
- The duplicated FMA3/FMA4 bodies make drift easy if regeneration is incomplete.
- Extended-precision complex arithmetic can magnify ABI or layout assumptions; any mismatch between `GFC_COMPLEX_17` and BLAS expectations would be high impact.
- The packed kernel’s manual indexing is dense and fragile, especially around tile-edge cleanup logic.

## Test/build signals
- Built only when `HAVE_GFC_COMPLEX_17` is defined.
- Symbol presence for the two entry points reflects feature-macro gating rather than local runtime CPU probing.
- Useful runtime signals include correct destination auto-allocation, shape mismatch errors, and consistent behavior across BLAS and non-BLAS paths for extended-precision complex cases.
