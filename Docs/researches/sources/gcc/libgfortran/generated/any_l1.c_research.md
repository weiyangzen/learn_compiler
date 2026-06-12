# Research: sources/gcc/libgfortran/generated/any_l1.c

## Purpose
Implements the transformational `ANY` intrinsic for kind-1 logical results by reducing one dimension of a logical array.

## Important APIs/Data Structures
- Exported entry point `any_l1`.
- `gfc_array_l1` descriptors for both result and generic logical source ABI.
- Descriptor helpers, `xmallocarray`, `runtime_error`, `internal_error`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`.

## Control Flow
The routine computes the reduced result shape, allocates or validates the output descriptor, and sets up stride/count arrays for all surviving dimensions. It coerces the source base pointer to a kind-1 logical view and iterates each destination section. For each section it scans the reduced axis until a true element is found, immediately emitting true; if no true element exists or the reduction length is zero, it writes false.

## Dependencies
- Enabled only when `HAVE_GFC_LOGICAL_1` is present.
- Uses libgfortran descriptor metadata and runtime error helpers.

## Integration Points
- Exported for generated Fortran code implementing `ANY(..., DIM=...)`.
- Accepts source logical descriptor sizes 1, 2, 4, 8, and optionally 16 through descriptor-size dispatch.

## Risks
- Incorrect descriptor rank/extent inputs can mis-shape the result buffer.
- The empty-reduction case must remain false; changing that would violate Fortran semantics.

## Test/Build Signals
- Compilation is conditioned on logical kind-1 support.
- Bounds-check mode should detect wrong caller-provided result extents.
- Tests should verify short-circuit truth detection and correct false results for empty slices.
