# Research: sources/gcc/libgfortran/generated/any_l16.c

## Purpose
Provides the kind-16 logical result specialization of the `ANY` intrinsic for libgfortran.

## Important APIs/Data Structures
- Exported function `any_l16`.
- `gfc_array_l16` result descriptor plus generic logical source descriptor `gfc_array_l1`.
- Shared descriptor macros, allocation helpers, and runtime diagnostics.

## Control Flow
This function follows the same rank-reducing traversal as other `ANY` variants: compute non-reduced extents, allocate or validate the destination, normalize the source to a kind-1 logical pointer, and iterate over every output section. Inside each section it breaks as soon as a true source element is found and writes true to the kind-16 result cell; if no true element exists, or the reduction axis is empty, it writes false.

## Dependencies
- Built only with `HAVE_GFC_LOGICAL_16`.
- Uses the common logical reduction infrastructure from `libgfortran.h`.

## Integration Points
- Selected when caller-visible result kind is logical*16.
- Depends on configure-time support for kind-16 logical representation and compatible descriptor metadata.

## Risks
- Mixed source/result logical widths increase sensitivity to descriptor misuse.
- The manual multidimensional counter logic is shared but still performance-critical and error-prone.

## Test/Build Signals
- Presence of the file in the build hinges on kind-16 logical support.
- Bounds-check failures give direct evidence of descriptor shape mismatches.
- Cross-kind runtime tests should confirm answers match `any_l1` with wider storage only.
