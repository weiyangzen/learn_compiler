# Research: sources/gcc/libgfortran/generated/iany_i2.c

## Purpose
Implements the `INTEGER(2)` specialization of `IANY`, reducing one dimension of an array by bitwise OR. It supports plain reduction, array masks, and scalar masks.

## Important APIs/Data Structures
- `iany_i2`, `miany_i2`, `siany_i2`.
- `gfc_array_i2` as both source and result descriptor type.
- `gfc_array_l1` for logical-array masks.
- `GFC_DESCRIPTOR_*`, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, and `bounds_equal_extents` from `libgfortran.h`.

## Control Flow
The main reduction path validates `DIM`, computes the length and stride of the reduced axis, derives extents and strides for the remaining axes, allocates or validates the destination descriptor, and iterates through every slice. Each slice initializes an accumulator to `0`, ORs in every value from the reduced axis, and stores the final result. Nonpositive reduced extents yield `0`.

The masked path adds a synchronized logical-mask traversal and only includes masked-in elements. The scalar-mask path either delegates to the unmasked routine or performs standalone result shaping and zero-fill when the scalar mask is false.

## Dependencies
Depends on `libgfortran.h` and `HAVE_GFC_INTEGER_2`. Runtime allocation, diagnostics, and mask normalization are all shared library services.

## Integration Points
This file participates in the generated libgfortran ABI for integer reduction intrinsics. Lowered Fortran code targeting `IANY` over `INTEGER(2)` arrays maps here through the standard descriptor interface.

## Risks
Like the other generated reduction files, this source contains `HAVE_BACK_ARG` preprocessor branches that appear unrelated to `IANY` and would merit scrutiny if the generator changes. The runtime path also assumes that source, destination, and mask descriptors agree on extents and strides in ways only partially checked at runtime.

## Test/Build Signals
Compilation is guarded by `#if defined (HAVE_GFC_INTEGER_2) && defined (HAVE_GFC_INTEGER_2)`. The file exposes three exported symbols and has explicit bounds-check branches for result-array and mask compatibility validation.
