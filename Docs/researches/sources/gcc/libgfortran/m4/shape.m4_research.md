# Research: sources/gcc/libgfortran/m4/shape.m4

## Purpose
- Generates implementations of the `SHAPE` intrinsic, returning the extents of each dimension of an array.

## Important APIs/Data Structures
- Exports `shape_<rtype_kind>` and uses a rank-one return descriptor of the selected integer kind.
- Uses `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DIMENSION_SET`.
- Allocates the result with `xmallocarray` when the caller has not provided storage.

## Control Flow
- Determines the source rank, allocates or validates a length-`rank` result descriptor, then fills each result element with `max(extent, 0)`.
- Handles empty descriptors by returning after allocation/validation without special iteration complexity.

## Dependencies
- Depends on `iparm.m4`, `libgfortran.h`, and runtime allocation support.
- Uses type metadata to choose the integer result kind.

## Integration Points
- Generates the typed runtime entry points used to implement the Fortran `SHAPE` intrinsic.
- Serves as a small descriptor-query companion to larger transformation intrinsics like `RESHAPE`.

## Risks
- Return descriptor validation is minimal compared with more complex intrinsics, so misuse would mostly surface as wrong-size outputs.
- The assumption that negative extents should report as zero is part of libgfortran’s descriptor normalization contract.

## Test/Build Signals
- Tests should cover arrays with zero extents and caller-supplied return descriptors.
- Build success mainly validates descriptor helper availability and type-selection logic.
