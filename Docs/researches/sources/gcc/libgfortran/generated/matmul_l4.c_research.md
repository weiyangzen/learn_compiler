# Research: sources/gcc/libgfortran/generated/matmul_l4.c

## Purpose

This file implements the `MATMUL` intrinsic for logical(kind=4) results (`GFC_LOGICAL_4`). Like the other logical specializations in libgfortran, it performs boolean matrix multiplication rather than arithmetic accumulation: an output element becomes true if any contracted-position pair from the two inputs is simultaneously true.

## Important APIs and Data Structures

- `matmul_l4(...)`: exported function implementing this specialization.
- `gfc_array_l4`: result descriptor for logical*4 arrays.
- `gfc_array_l1`: generic input descriptor type used for logical arrays irrespective of their element width.
- Key descriptor/runtime macros from `libgfortran.h`:
  - `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`
  - `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`
  - `GFC_DESCRIPTOR_SIZE`
  - `GFC_DIMENSION_SET`
  - `size0`, `xmallocarray`
  - `runtime_error`, `internal_error`
- `GFOR_POINTER_TO_L1`: converts the raw input base pointer into a normalized logical-byte traversal view.
- Important locals include per-dimension extents, byte strides, result strides, and the `a_kind`/`b_kind` runtime logical-size selectors.

## Control Flow

1. The function begins with a rank assertion requiring at least one operand to be rank 2.
2. It allocates the destination if needed, deriving output extents from the operands:
   - `rank(a)==1` implies a single-row left operand
   - `rank(b)==1` implies a single-column right operand
   - otherwise it forms a 2-D result with extents `(extent(a,0), extent(b,1))`
3. If the result already exists and bounds checking is active, it validates the existing extents against the implied output shape and raises `runtime_error` on mismatch.
4. It reads the logical storage size of each input descriptor. Sizes 1/2/4/8 and optionally 16 are accepted; anything else triggers `internal_error`.
5. It normalizes the input base pointers with `GFOR_POINTER_TO_L1`.
6. Rank-1 operands are converted into degenerate matrices by setting one loop count to 1 and zeroing the absent stride.
7. The main nested loops walk output columns (`y`) and rows (`x`). For each result cell:
   - initialize the destination value to false
   - scan across the contracted dimension
   - if both current logical inputs are true, write true and stop scanning early
8. Pointer adjustments at the end of the loops restore the left input base to the next logical row block and advance the right input and destination bases to the next output column.

## Dependencies

- The file depends almost entirely on `libgfortran.h` for descriptor interpretation, allocation, runtime diagnostics, and logical normalization helpers.
- `<assert.h>` is used for debug-time consistency checks.
- The specialization exists only when `HAVE_GFC_LOGICAL_4` is defined.
- Optional handling of 16-byte input logicals is gated by `HAVE_GFC_LOGICAL_16`.

## Integration Points

- This function is one member of a generated family of logical `MATMUL` implementations, selected by result kind.
- It is designed to accept mixed input logical kinds through the generic `gfc_array_l1` descriptor interface, making runtime size inspection an integration requirement.
- It cooperates with callers that may either pass an already-shaped result descriptor or an unallocated one needing storage.
- Bounds checking behavior is coordinated through the shared `compile_options.bounds_check` runtime option.

## Risks

- The boolean semantics are implicit in the implementation rather than obvious from the name alone; a reader expecting arithmetic accumulation could misread the behavior.
- Byte-stride traversal over normalized logical pointers depends on descriptor metadata being correct; malformed descriptors would be dangerous here.
- Early loop exit makes performance data-dependent and can conceal worst-case cost in tests dominated by dense true values or sparse false values.
- The code uses generated, repetitive structure across result kinds, so template-level mistakes would affect sibling files as well.
- Shape conformance for the contraction dimension is guarded by `assert`, which disappears in non-debug builds.

## Test/Build Signals

- `#if defined(HAVE_GFC_LOGICAL_4)` is the build gate for this source.
- Bounds-check runtime errors document the expected failure mode for mismatched preallocated result descriptors.
- The `assert(count == GFC_DESCRIPTOR_EXTENT(b,0))` check exposes the assumed shape contract for the inner dimension in debug builds.
- Acceptance of several input logical storage sizes indicates useful compatibility cases for targeted runtime tests.
