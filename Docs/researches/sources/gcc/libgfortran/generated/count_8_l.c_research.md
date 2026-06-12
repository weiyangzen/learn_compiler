# Research: sources/gcc/libgfortran/generated/count_8_l.c

## Purpose
Implements `COUNT` with kind-8 integer outputs, counting true values along a selected dimension of a logical array.

## Important APIs/Data Structures
- Exported entry point `count_8_l`.
- `gfc_array_i8` destination descriptor and generic logical source descriptor.
- Descriptor macros and runtime helpers used across libgfortran reductions.

## Control Flow
The routine computes the output shape by deleting the requested dimension, allocates or validates the result descriptor, and builds source/destination stride metadata. It normalizes the source logical pointer to a kind-1 walk, then iterates every output section and accumulates the number of true values over the reduced axis in a `GFC_INTEGER_8`. Empty reductions emit zero.

## Dependencies
- Requires `HAVE_GFC_INTEGER_8`.
- Uses common descriptor traversal code paths from the runtime.

## Integration Points
- Supports `COUNT` calls whose result kind is integer*8.
- Its source-kind dispatch depends on the configured set of logical kinds.

## Risks
- Traversal correctness still depends on caller-supplied descriptor integrity.
- Unsupported source logical widths abort with `internal_error`.

## Test/Build Signals
- Build presence is controlled by kind-8 integer support.
- Bounds-check mode should catch wrong result extents.
- Runtime tests should check large counts, empty slices, and consistency with scalar counting.
