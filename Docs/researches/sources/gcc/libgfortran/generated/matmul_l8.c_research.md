# Research: sources/gcc/libgfortran/generated/matmul_l8.c

## Purpose

This generated source implements `MATMUL` for logical(kind=8) results (`GFC_LOGICAL_8`). Its semantics match the logical family rather than numeric matmul: every output cell is the short-circuited OR over `(*pa && *pb)` across the contracted dimension.

## Important APIs and Data Structures

- `matmul_l8(...)`: public runtime function for this specialization.
- `gfc_array_l8`: descriptor for the logical*8 result array.
- `gfc_array_l1`: generic descriptor type used for the logical inputs.
- Descriptor and runtime helpers:
  - `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`
  - `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`
  - `GFC_DESCRIPTOR_SIZE`
  - `GFC_DIMENSION_SET`
  - `xmallocarray`, `size0`
  - `runtime_error`, `internal_error`
- `GFOR_POINTER_TO_L1(...)`: normalizes input pointers so the algorithm can traverse logical values independent of source kind width.
- Working state includes normalized base pointers (`abase`, `bbase`), result pointer (`dest`), shape counts, byte strides, and logical-size tags.

## Control Flow

1. The function asserts a valid rank pattern: at least one operand must be rank 2.
2. If the destination descriptor has no backing storage, it computes the correct output shape and allocates a buffer for `GFC_LOGICAL_8` elements.
3. If the destination already exists and bounds checking is on, it verifies extents dimension-by-dimension against the implied result shape.
4. It inspects the runtime element size of each input descriptor and accepts logical kinds 1, 2, 4, 8, and optionally 16 bytes. Unsupported sizes raise `internal_error`.
5. Both input bases are converted with `GFOR_POINTER_TO_L1`.
6. Rank-1 handling rewrites the iteration model:
   - rank-1 left operand means `xcount = 1`, `xstride = 0`
   - rank-1 right operand means `ycount = 1`, `ystride = 0`
   - corresponding result strides are zeroed so vector results can still be addressed by the common loop body
7. The nested iteration computes each output element:
   - set destination false
   - walk `n` across the contracted dimension
   - as soon as `*pa && *pb` is true, set destination true and break
8. End-of-loop pointer arithmetic repositions the bases for the next row/column without rebuilding indexes from scratch.

## Dependencies

- `libgfortran.h` provides nearly all nontrivial dependencies: descriptor ABI, memory allocation, runtime errors, logical-kind conversion support, and bounds-check configuration.
- `<assert.h>` contributes debug-only validation.
- Build presence depends on `HAVE_GFC_LOGICAL_8`.
- Optional support for 16-byte input logicals depends on `HAVE_GFC_LOGICAL_16`.

## Integration Points

- The function is part of libgfortran’s generated intrinsic runtime set and is chosen when the result kind is logical*8.
- It integrates with mixed-kind logical callers through runtime descriptor-size inspection rather than static overloading on every input kind combination.
- Destination allocation behavior allows the caller to pass either a preallocated descriptor or a null-backed descriptor requiring allocation.
- The implementation participates in the same bounds-check regime as other libgfortran intrinsics through `compile_options.bounds_check`.

## Risks

- The shared `gfc_array_l1` input interface makes correctness depend on runtime descriptor metadata and conversion macros rather than compile-time type separation.
- The stride-zero trick for rank-1 operands is subtle and easy to misunderstand during maintenance.
- `assert` protects some shape assumptions only in debug builds; release builds rely on the surrounding runtime contract.
- Since the routine short-circuits on the first matching true pair, test data with early matches can hide full-loop behavior and worst-case traversal cost.
- This file is mechanically similar to `matmul_l4.c` and `matmul_l16.c`, so duplicated template issues are a realistic risk.

## Test/Build Signals

- `HAVE_GFC_LOGICAL_8` is the compile-time presence signal.
- The runtime extent-mismatch messages show the intended checked-build failure behavior.
- The contraction-dimension equality assertion is the main direct shape-signal inside the function body.
- The accepted input kind sizes define a straightforward matrix of compatibility tests across logical storage widths.
