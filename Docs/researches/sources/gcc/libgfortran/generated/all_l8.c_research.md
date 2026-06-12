# Research: sources/gcc/libgfortran/generated/all_l8.c

## Purpose
Implements `ALL` with kind-8 logical output, reducing one dimension of a logical array while preserving the remaining extents.

## Important APIs/Data Structures
- Exported symbol `all_l8`.
- `gfc_array_l8` result descriptor and generic logical source descriptor.
- Descriptor macros and runtime helpers from `libgfortran.h`.

## Control Flow
The function gathers extents and source strides for all non-reduced dimensions, then either allocates a rank-reduced destination descriptor or validates one supplied by the caller. It normalizes the source pointer to a kind-1 logical walk and loops through every result section. For each section it scans the reduced axis, short-circuiting to false on the first zero-valued logical; if the axis length is zero or every element is true, it writes true to the destination.

## Dependencies
- Available only under `HAVE_GFC_LOGICAL_8`.
- Shares the common reduction framework used by other `ALL` kind specializations.

## Integration Points
- Runtime lowering can select this variant when `ALL` must return kind-8 logical values.
- Input logical kind conversion depends on the descriptor size values configured elsewhere in libgfortran.

## Risks
- Incorrect descriptor extents can lead to premature returns or bad traversal if bounds checking is disabled.
- Any change to logical representation assumptions must stay consistent with `GFOR_POINTER_TO_L1`.

## Test/Build Signals
- Compilation is gated by kind-8 logical support.
- Bounds-check runs should catch mismatched preallocated result shapes.
- Unit coverage should verify zero-length reductions and mixed-kind logical inputs.
