# Research: sources/gcc/libgfortran/m4/unpack.m4

## Purpose
- Generates implementations of the Fortran `UNPACK` intrinsic, scattering a vector into an array shape under control of a mask and optional field values.

## Important APIs/Data Structures
- Implements two entry points: one using only `vector` and `mask`, and one using `vector`, `mask`, and a `field` array.
- Uses result, vector, field, and mask descriptors with per-dimension strides/extents and `GFC_DIMENSION_SET`.
- Calls `xmallocarray` and `runtime_error` when allocating or validating the result descriptor.

## Control Flow
- For a null result base address, it allocates a result shaped like the mask; otherwise it validates the supplied descriptor against mask extents.
- Traverses the mask in element order; true mask entries consume the next vector element, while false entries either leave the element untouched or copy from `field`.
- Empty arrays short-circuit after descriptor setup.

## Dependencies
- Depends on `iparm.m4`, `libgfortran.h`, `string.h`, and runtime allocation/error helpers.
- Assumes mask extents define the full result shape.

## Integration Points
- Generates type-specialized runtime support for `UNPACK`.
- Conceptually pairs with `PACK` while sharing descriptor-walking patterns with `RESHAPE` and `SPREAD`.

## Risks
- The vector-consumption cursor must remain synchronized with true mask counts; mismatches would corrupt output without obvious local symptoms.
- Two related entry points duplicate substantial descriptor logic, so fixes need to be applied in both paths.

## Test/Build Signals
- Tests should cover both fieldless and field-backed forms, especially sparse masks and empty selections.
- Build success confirms the generated code can resolve descriptor helpers and compile both entry-point variants.
