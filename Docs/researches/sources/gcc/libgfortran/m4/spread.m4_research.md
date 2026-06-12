# Research: sources/gcc/libgfortran/m4/spread.m4

## Purpose
- Generates implementations of the `SPREAD` intrinsic, inserting a new dimension and replicating source elements along it.

## Important APIs/Data Structures
- Handles both array and scalar-source cases, exporting a general routine and `spread_scalar_<rtype_code>`.
- Uses descriptor rank/extent/stride helpers and `GFC_DIMENSION_SET` to allocate or validate the result shape.
- Tracks copied extents, source strides, result strides, and the requested copy count `ncopies`.

## Control Flow
- The general routine computes the result rank as source rank plus one, validates `along`, allocates or validates the return descriptor, and then replicates each source element `ncopies` times into the new dimension.
- The scalar fast path handles the simpler rank-one result case directly.
- Empty extents or invalid destination shapes trigger early returns or runtime errors.

## Dependencies
- Depends on `iparm.m4`, `libgfortran.h`, `string.h`, and runtime helpers like `xmallocarray` and `runtime_error`.
- Requires descriptor semantics for both contiguous and strided results.

## Integration Points
- Generates typed runtime support for the Fortran `SPREAD` intrinsic.
- Shares descriptor traversal patterns with `RESHAPE`, `PACK`, and `UNPACK`.

## Risks
- Rank growth and inserted-dimension placement make descriptor-shape validation easy to get wrong.
- The scalar special case duplicates some logic from the general path, so maintenance can drift.
- Large `ncopies` directly influence allocation size and loop counts, making overflow or size miscalculation especially important.

## Test/Build Signals
- Good targeted tests cover scalar versus array sources, inserted dimensions at the front/middle/end, and zero-copy or zero-extent cases.
- Build success confirms both the general and scalar specialized entry points compile for each emitted kind.
