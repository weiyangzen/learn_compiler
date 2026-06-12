# Research: sources/gcc/libgfortran/m4/reshape.m4

## Purpose
- Generates implementations of the `RESHAPE` intrinsic, rebuilding an array to a target shape with optional `PAD` and `ORDER` arguments.

## Important APIs/Data Structures
- Defines a one-dimensional `shape_type` descriptor for the `SHAPE` and `ORDER` vectors.
- Uses per-array stride/extent arrays for result, source, and optional pad descriptors.
- Calls `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and `GFC_ASSERT`.

## Control Flow
- Validates the requested rank against the return descriptor and materializes `shape_data` from the shape vector.
- Allocates or validates the result descriptor, then checks source and optional pad extents.
- If `ORDER` is present, remaps result dimensions accordingly, then fills the destination by traversing source data and falling back to pad data once source elements are exhausted.

## Dependencies
- Depends on `iparm.m4`, `libgfortran.h`, and runtime allocation/error helpers.
- Requires consistent descriptor semantics for rank, extent, stride, and shape vectors.

## Integration Points
- Generates per-kind `RESHAPE` runtime implementations.
- Shares multidimensional traversal idioms with `PACK`, `UNPACK`, and `SPREAD`, but has the most involved shape-validation logic of the group.

## Risks
- Shape, order, and pad interactions create many edge cases, especially zero extents and partially exhausted source data.
- Result descriptor validation is strict; mismatches surface as runtime errors rather than silent reshaping.
- Manual remapping of dimensions through `ORDER` is easy to break with off-by-one mistakes.

## Test/Build Signals
- The strongest tests cover zero extents, insufficient source with and without pad, and nontrivial `ORDER` permutations.
- Build success confirms the generator can emit and compile complex descriptor-manipulating code for each supported kind.
