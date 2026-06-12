# Research: sources/gcc/libgfortran/generated/matmulavx128_i2.c

## Purpose
This generated source implements AVX128-targeted `MATMUL` routines for `GFC_INTEGER_2` arrays in libgfortran. It provides both `matmul_i2_avx128_fma3` and `matmul_i2_avx128_fma4`, enabling runtime selection based on available FMA instruction support.

## Important APIs and Data Structures
- `gfc_array_i2`: descriptor type for 2-byte integer Fortran arrays.
- `blas_call`: type-specific GEMM callback signature using `GFC_INTEGER_2`.
- Descriptor macros: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`.
- Runtime services: `xmallocarray`, `runtime_error`, `compile_options.bounds_check`, `internal_proto`.
- Hot-kernel state: `t1` temporary packed buffer, block counters (`ii`, `jj`, `ll`), section sizes (`isec`, `jsec`, `lsec`), and unrolled accumulators `f11`..`f44`.
- Convenience macros local to each function: `POW3`, `min`, `max`.

## Control Flow
The file is emitted only when `HAVE_GFC_INTEGER_2` is defined. Within that scope it conditionally defines:
- `matmul_i2_avx128_fma3` for `HAVE_AVX && HAVE_FMA3 && HAVE_AVX128`
- `matmul_i2_avx128_fma4` for `HAVE_AVX && HAVE_FMA4 && HAVE_AVX128`

Both implementations follow the same sequence:
1. Verify the operand-rank precondition with `assert`.
2. Allocate and dimension `retarray` if it is not already allocated.
3. Under bounds checking, validate any preexisting destination extents.
4. Compute result strides and logical dimensions from operand rank and descriptor stride metadata.
5. Treat rank-1 operands as implicit row/column matrices and validate the shared reduction extent.
6. Try a BLAS callback when unit-stride conditions and the cubic threshold test pass.
7. If BLAS is not used, enter the tuned blocked kernel for the most contiguous rank-2 case. This kernel clears the output, uses a packed `a` tile buffer, iterates over 512-column by 256-depth by 256-row tiles, and updates 4x4 result fragments through scalar accumulators.
8. If the tuned conditions are not met, execute one of the fallback scalar implementations selected by stride/rank pattern.

## Dependencies
- Includes `libgfortran.h`, `<string.h>`, and `<assert.h>`.
- Uses `malloc` and `free` for the packed panel buffer.
- Depends on the compile-time feature macros for type availability and AVX/FMA target emission.
- Inherits its algorithm structure from generated `matmul.m4` output rather than handwritten per-type code.

## Integration Points
- Participates in libgfortran’s internal dispatch for `MATMUL` on 16-bit integer element types.
- Accepts `try_blas`, `blas_limit`, and a `gemm` callback from higher layers, so performance policy is partly controlled by the caller/front end.
- Consumes standard Fortran descriptors, making it compatible with vector-matrix, matrix-vector, and matrix-matrix shapes expressed through the runtime descriptor API.
- Exposes separate FMA3/FMA4 symbols, implying a surrounding CPU-feature dispatcher chooses the final implementation.

## Risks
- Integer accumulation in `GFC_INTEGER_2` is especially narrow, so overflow risk is high for nontrivial products.
- The tuned path allocates a temporary panel but does not guard against `malloc` failure in this function body.
- Generated duplication means direct edits here are fragile unless mirrored back into the generator template.
- The BLAS path depends on leading dimensions and transpose flags derived from stride checks; any mismatch between descriptor semantics and backend expectations would be hard to diagnose.
- Only a subset of stride patterns reaches the optimized kernel, so performance is sensitive to descriptor layout.

## Test and Build Signals
- Symbol emission is fully controlled by `HAVE_GFC_INTEGER_2`, `HAVE_AVX`, `HAVE_FMA3`, `HAVE_FMA4`, and `HAVE_AVX128`.
- `assert` and `runtime_error` provide the main internal correctness signals.
- The code explicitly handles zero-sized products with an early return after clearing the output.
- No local tests are embedded; practical verification comes from successful target-specific compilation and external MATMUL regression coverage for 2-byte integer arrays.
