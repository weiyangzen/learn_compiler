# Research: sources/gcc/libgfortran/generated/matmul_c8.c

## Purpose

This file is the generated `MATMUL` implementation for libgfortran’s `GFC_COMPLEX_8` type, enabled under `HAVE_GFC_COMPLEX_8`. It provides the runtime code path for complex matrix multiplication over this precision, including descriptor-driven result allocation, shape checking, optional BLAS offload, and multiple optimized or generic loop implementations.

## Important APIs/Data Structures

- `void matmul_c8(gfc_array_c8 *retarray, gfc_array_c8 *a, gfc_array_c8 *b, int try_blas, int blas_limit, blas_call gemm)`: exported runtime entry point.
- `gfc_array_c8`: Fortran array descriptor for the destination and operands.
- `GFC_COMPLEX_8`: the complex element type used throughout arithmetic and in the BLAS callback signature.
- `blas_call`: typedef for the GEMM callback accepting `GFC_COMPLEX_8` scalars, operands, and leading dimensions.
- Descriptor/runtime support from `libgfortran.h`: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`, `size0`, `xmallocarray`, `runtime_error`.
- Implementation variants compiled into the unit: `matmul_c8_avx`, `matmul_c8_avx2`, `matmul_c8_avx512f`, `matmul_c8_avx128_fma3`, `matmul_c8_avx128_fma4`, and `matmul_c8_vanilla`.

## Control Flow

The top-level `matmul_c8` uses lazy CPU dispatch. A static function pointer is read atomically; if unset, the code chooses the best implementation supported by both the build and the host CPU, stores it, and reuses that choice on subsequent calls. Intel detection prefers AVX-512F, then AVX2 with FMA, then AVX. AMD detection prefers AVX128 FMA3 or FMA4 helpers when compiled.

Inside the chosen implementation, the setup sequence is consistent:

- Assert that not both operands are rank 1.
- Normalize the rank-1 cases so `a` behaves as `[1,count]` and `b` as `[count,1]`.
- Allocate `retarray` and populate descriptor bounds if the destination storage is absent.
- If the destination is preallocated and bounds checking is active, compare its extents against the expected MATMUL result shape.
- Read strides and extents from the descriptors, then reject incompatible inner dimensions.

The compute phase chooses among several paths:

- BLAS path: available when `try_blas` is enabled, stride contiguity constraints are satisfied, and the operation size exceeds the cube of `blas_limit`. It computes transpose or conjugate-transpose flags from stride orientation and `try_blas` bits, then calls the supplied `gemm`.
- Tuned blocked kernel: when result x-stride, `a` x-stride, and `b` x-stride are all unit and `b` is rank 2, it enters a blocked kernel derived from a superscalar GEMM reference. The code initializes `c`, allocates a packed buffer `t1`, iterates over column/reduction/row blocks, and updates vector-like `4x4` tiles with explicit edge handling.
- Favorable contiguous loops: if `aystride == 1` and `bxstride == 1`, compute dot products with simpler nested loops that avoid the generic stride multiplications.
- General fallback: either zero the destination and accumulate into it directly when `axstride < aystride`, or compute each output element via a local accumulator when the source layout suggests that access order.

When the file is built without AVX-family support, the `#else` section exports a single vanilla implementation with the same semantic branches minus the dispatch wrapper.

## Dependencies

- `libgfortran.h` is the main dependency for descriptor operations, allocation, error reporting, compiler-option access, and prototype/export macros.
- `assert.h` provides invariant checking; `string.h` is inherited from the template include set.
- Standard allocation functions `malloc` and `free` support the packed workspace in the blocked kernel.
- GCC-specific builtins provide CPU feature checks and atomic dispatch-pointer initialization.
- External BLAS integration is optional and arrives through the `gemm` function pointer supplied by the caller.

## Integration Points

- Consumed by GNU Fortran runtime call sites implementing `MATMUL` for the complex kind mapped to `GFC_COMPLEX_8`.
- Interacts with libgfortran’s descriptor ABI, so integration correctness depends on consistent rank/stride/extents supplied by surrounding runtime code.
- Connects to optional BLAS acceleration configured by the front end or runtime policy through `try_blas`, `blas_limit`, and `gemm`.
- Mirrors the structure of other generated `matmul_*` files, which is important for cross-kind consistency and generator maintenance.

## Risks

- Because the file is generated and highly duplicated across types, fixes made here alone are likely incomplete.
- The combination of stride-sensitive fast paths and implicit transpose detection makes descriptor correctness critical.
- The blocked kernel’s manually unrolled tile logic is complex and has many remainder cases, increasing maintenance risk.
- CPU dispatch assumptions are vendor-specific and may not capture all relevant microarchitectures.
- Very large arrays may stress the `index_type` to `int` narrowing at the BLAS boundary or expose build-specific overflow assumptions.

## Test/Build Signals

- The file is active only when `HAVE_GFC_COMPLEX_8` is defined during the build.
- Optimized variants appear only when corresponding AVX/FMA feature macros are enabled.
- `runtime_error` calls provide clear negative signals for extent mismatches and invalid MATMUL shapes.
- `export_proto(matmul_c8)` marks this as a public libgfortran runtime entry point, while `internal_proto(...)` marks helper implementations expected elsewhere in the runtime build.
- Good validation coverage would include BLAS-triggering large contiguous cases, scalar fallback with non-unit strides, rank-1 operand cases, and hosts that exercise different dispatch choices.
