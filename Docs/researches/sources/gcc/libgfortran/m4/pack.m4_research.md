# Research: sources/gcc/libgfortran/m4/pack.m4

## Purpose
- Generates implementations of the Fortran `PACK` intrinsic, collapsing selected array elements into a rank-one result vector.

## Important APIs/Data Structures
- Uses array, mask, optional vector, and return descriptors plus stride/extent arrays for source, mask, and result traversal.
- Relies on `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`.
- Uses `xmallocarray` and `runtime_error` when allocating or validating the result descriptor.

## Control Flow
- Computes source and mask extents, counts the number of selected elements, and either allocates a rank-one result or validates a supplied descriptor.
- Traverses the source and mask in element order, copying selected elements into the result.
- If the optional `VECTOR` is present and longer than the packed selection, the tail of the result is filled from `VECTOR`.

## Dependencies
- Depends on `iparm.m4`, `libgfortran.h`, and runtime allocation/error helpers.
- Requires consistent mask extents and logical mask storage semantics from the descriptor ABI.

## Integration Points
- Expands into type-specialized generated `PACK` implementations in libgfortran.
- Uses the same descriptor traversal idioms as `UNPACK`, `RESHAPE`, and `SPREAD`.

## Risks
- Result-length counting and tail fill semantics must match the Fortran standard exactly; off-by-one errors would surface only with optional `VECTOR`.
- Descriptor validation is split between allocation and caller-supplied return paths, increasing maintenance complexity.
- Mask and source pointer arithmetic must stay synchronized across arbitrary ranks.

## Test/Build Signals
- The most useful tests cover scalar versus array masks, empty selections, and `VECTOR` tail fill behavior.
- Build success shows the generated code can resolve descriptor helpers, allocation helpers, and type guards for the configured kind.
