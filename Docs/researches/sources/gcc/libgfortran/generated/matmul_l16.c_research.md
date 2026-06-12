# Research: sources/gcc/libgfortran/generated/matmul_l16.c

## Purpose

This generated source implements the Fortran `MATMUL` intrinsic for a 16-byte logical result (`GFC_LOGICAL_16`) while accepting logical input arrays through generic logical descriptors. Semantically, the computation behaves like boolean matrix multiplication: each output element becomes true if any pair of corresponding input elements in the contracted dimension are both true.

## Important APIs and Data Structures

- `matmul_l16(...)`: exported runtime entry point.
- `gfc_array_l16`: destination descriptor for logical(kind=16) results.
- `gfc_array_l1`: input descriptor type used generically for logical arrays of varying storage sizes.
- Descriptor helpers from `libgfortran.h`:
  - `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`
  - `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`
  - `GFC_DESCRIPTOR_SIZE`
  - `GFC_DIMENSION_SET`
  - `size0`, `xmallocarray`
  - `runtime_error`, `internal_error`
- `GFOR_POINTER_TO_L1(...)`: normalizes the input base pointer so differently sized logical kinds can be traversed through a byte-addressed logical view.
- Core locals:
  - `rxstride`, `rystride` for destination stepping
  - `xstride`, `ystride`, `astride`, `bstride` for input stepping
  - `xcount`, `ycount`, `count` for shape
  - `a_kind`, `b_kind` for runtime logical-kind dispatch.

## Control Flow

1. The function asserts that at least one operand is rank 2.
2. If the destination buffer is absent, it computes the output descriptor shape from the operands and allocates storage with `xmallocarray`.
3. If the destination already exists and bounds checking is enabled, it validates that the preexisting extents match the implied `MATMUL` result shape.
4. The function reads `a_kind` and `b_kind` from the descriptors and accepts logical element sizes 1, 2, 4, 8, and optionally 16 bytes. Unsupported logical widths trigger `internal_error`.
5. It converts both input base pointers with `GFOR_POINTER_TO_L1`, letting the rest of the code traverse values through a normalized logical representation.
6. Rank-1 operands are treated as degenerate matrices:
   - rank-1 `a` sets `xcount = 1`, zeroes `xstride`, and also forces `rxstride = 0`
   - rank-1 `b` sets `ycount = 1`, zeroes `ystride`, and forces `rystride = 0`
7. The nested loops iterate `y`, then `x`, then contracted index `n`:
   - initialize `*dest = 0`
   - scan along `count`
   - if `*pa && *pb`, set `*dest = 1` and `break`
8. After each output element, pointer arithmetic advances `dest` and the input bases using byte strides and descriptor strides.

This is not arithmetic matrix multiplication. The inner loop is an existential boolean reduction with short-circuit behavior.

## Dependencies

- `libgfortran.h` supplies the descriptor ABI, allocation helpers, error reporting, logical-kind conversion macros, and compile options.
- `<assert.h>` provides debug-time rank and shape assumptions.
- Build inclusion depends on `HAVE_GFC_LOGICAL_16`.
- Support for 16-byte input logical kinds inside the normalization logic is further gated by `HAVE_GFC_LOGICAL_16`.

## Integration Points

- This routine is part of libgfortran’s typed intrinsic runtime surface and is selected when the result kind is logical*16.
- It interoperates with callers that may pass logical arrays of different source kinds through `gfc_array_l1`, performing runtime size inspection rather than requiring a separate function per input width.
- The global `compile_options.bounds_check` flag changes whether mismatched preallocated result descriptors are rejected with runtime errors.
- Result allocation is deferred until call time if the caller supplies an unallocated descriptor.

## Risks

- The code assumes that `GFOR_POINTER_TO_L1` plus byte strides accurately normalize all supported logical representations; any mismatch in descriptor size metadata would corrupt traversal.
- Short-circuiting on the first true conjunction is correct for boolean semantics, but it means performance depends heavily on data distribution.
- For rank-1 cases, zeroing `rxstride` or `rystride` is intentional but nonobvious; future edits could easily break this degenerate-matrix handling.
- Unsupported logical sizes terminate through `internal_error`, which is appropriate for ABI violations but harsh if descriptor corruption reaches this layer.
- Because the file is generated and duplicated across logical result sizes, template defects would propagate across the family.

## Test/Build Signals

- Compile-time gating by `HAVE_GFC_LOGICAL_16` is the main build signal for whether this specialization exists.
- Runtime error strings for incorrect return extents provide clear negative-test expectations when bounds checking is enabled.
- `assert(count == GFC_DESCRIPTOR_EXTENT(b,0))` in the rank-normalization path exposes a debug-build shape check for the contracted dimension.
- The accepted logical sizes in the `a_kind`/`b_kind` checks indicate the intended compatibility matrix for input descriptors.
