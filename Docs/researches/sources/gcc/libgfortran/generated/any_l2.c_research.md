# Research: sources/gcc/libgfortran/generated/any_l2.c

## Purpose
Implements the `ANY` reduction with a kind-2 logical destination array.

## Important APIs/Data Structures
- Exported symbol `any_l2`.
- `gfc_array_l2` result descriptor and generic logical source descriptor.
- Descriptor macros, `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.

## Control Flow
The function removes the selected dimension from the source shape, then allocates or validates a rank-reduced destination. It builds stride/count arrays for the remaining dimensions, normalizes the source base pointer to kind-1 logical elements, and loops over each output section. The inner loop scans the reduced axis and short-circuits on the first true element; otherwise it leaves the result false, including for zero-length reductions.

## Dependencies
- Guarded by `HAVE_GFC_LOGICAL_2`.
- Uses common libgfortran runtime support and descriptor ABI.

## Integration Points
- Called by libgfortran lowering when `ANY` returns logical kind 2.
- Works with source logical kinds supported by descriptor-size dispatch.

## Risks
- Incorrect handling of negative or zero extents would distort the defined empty-result semantics.
- Descriptor mismatch checks only fire when bounds checking is enabled.

## Test/Build Signals
- Build inclusion requires logical kind-2 availability.
- Runtime tests should compare answers against scalarized `ANY` behavior on sliced dimensions.
- Bounds-check mode provides a signal for malformed result descriptors.
