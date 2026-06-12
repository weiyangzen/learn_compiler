# Research: sources/gcc/libgfortran/generated/any_l8.c

## Purpose
Implements `ANY` for kind-8 logical outputs, reducing one source dimension into a rank-minus-one result array.

## Important APIs/Data Structures
- Exported entry point `any_l8`.
- `gfc_array_l8` result descriptor with shape metadata.
- Shared descriptor helpers, allocation, and error-reporting facilities from libgfortran.

## Control Flow
The function first computes the output shape and source stride layout with the requested dimension removed. It allocates the destination if needed or validates a preexisting one, then normalizes the source pointer to kind-1 logical storage. The main loop walks every output section and scans the reduced axis until it finds a true source element. It writes true on success, false otherwise, and treats empty reductions as false.

## Dependencies
- Requires `HAVE_GFC_LOGICAL_8`.
- Uses common descriptor and runtime utilities from `libgfortran.h`.

## Integration Points
- Serves runtime calls for `ANY` when the caller expects logical kind 8.
- Depends on descriptor-size conventions shared with the other logical reduction intrinsics.

## Risks
- Preallocated destination descriptors can be wrong when bounds checks are off, leaving silent misbehavior possible.
- The source-kind dispatch path will hard-fail on unsupported logical widths.

## Test/Build Signals
- Compilation requires logical kind-8 support.
- Bounds-check runs should trap bad result extents.
- Semantic tests should confirm behavior matches other `ANY` kinds on the same inputs.
