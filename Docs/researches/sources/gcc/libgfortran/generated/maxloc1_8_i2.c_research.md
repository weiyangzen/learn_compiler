# Research: sources/gcc/libgfortran/generated/maxloc1_8_i2.c

## Purpose
This generated source implements `MAXLOC` on `INTEGER(2)` arrays, returning `INTEGER(8)` index results. It includes unmasked, array-masked, and scalar-masked entry points following the shared libgfortran reduction template.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_i2`, `mmaxloc1_8_i2`, `smaxloc1_8_i2`.
- Descriptor types: `gfc_array_i2` for the source, `gfc_array_i8` for the destination, `gfc_array_l1` for array masks.
- Shared metadata helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`.
- Runtime services: `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Internal iteration state: `count[]`, `extent[]`, `sstride[]`, `dstride[]`, `mstride[]`, `delta`, `mdelta`.

## Control Flow
- `maxloc1_8_i2` validates `DIM`, constructs the reduced-shape result descriptor when needed, and iterates over all slices that remain after removing the reduced dimension.
- For each slice it scans `GFC_INTEGER_2` elements, maintaining the current maximum and 1-based location. The `back` flag controls whether ties overwrite the previous winning index.
- `mmaxloc1_8_i2` converts the logical mask to `LOGICAL(1)` addressing, checks extents under bounds checking, and suppresses comparisons for masked-out elements.
- `smaxloc1_8_i2` is a wrapper that either reuses the plain reducer or emits zero-filled results when the scalar mask disables the entire reduction.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Requires `HAVE_GFC_INTEGER_2` and `HAVE_GFC_INTEGER_8`.
- Tied to libgfortran’s descriptor representation, bounds-checking hooks, allocation helper, and runtime diagnostics.

## Integration Points
- Chosen by compiler-generated Fortran runtime calls for `MAXLOC` on `INTEGER(2)` inputs with `INTEGER(8)` results.
- Integrates directly with Fortran `MASK=` lowering through its dedicated `m...` and `s...` entry points.
- Assumes caller descriptors already encode the source shape and strides in libgfortran format.

## Risks
- The code normalizes negative extents to zero and returns early for empty shapes, so bugs in descriptor extent construction can surface as silent empty reductions.
- All iteration is pointer arithmetic over descriptor strides; invalid strides would produce incorrect memory traversal.
- The file is template-generated, making cross-variant regression risk higher than file-local risk.

## Test/Build Signals
- Public runtime exposure is visible through `export_proto(...)`.
- Compile-time kind guards ensure the file is only built where the source and result integer kinds exist.
- Runtime checks cover `DIM`, return rank/extents, and mask extent equality, but no dedicated tests are embedded here.
