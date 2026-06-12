# Research: sources/gcc/libgfortran/generated/minloc0_8_i2.c

## Purpose
- This file implements generated full-array `MINLOC` support for `INTEGER(2)` inputs with `INTEGER(8)` result coordinates.
- It exposes `minloc0_8_i2`, `mminloc0_8_i2`, and `sminloc0_8_i2`.

## Important APIs/Data Structures
- `gfc_array_i2 *array` is the source descriptor over `GFC_INTEGER_2`.
- `gfc_array_i8 *retarray` is a rank-sized vector of `GFC_INTEGER_8` coordinates.
- The generated iterator uses `count[]`, `extent[]`, `sstride[]`, and `mstride[]` instead of nested loops.
- Mask descriptors are normalized via `GFOR_POINTER_TO_L1` after validating supported logical sizes.

## Control Flow
- Rank is validated first, `retarray` is allocated or bounds-checked, and empty extents return zeros.
- `minloc0_8_i2` performs the unmasked scan and uses `back` to switch between first and last equal minima.
- `mminloc0_8_i2` adds array-mask filtering and writes zeros when nothing is selected by the mask.
- `sminloc0_8_i2` provides the scalar logical shortcut path.

## Dependencies
- `libgfortran.h` is the functional dependency for descriptors, runtime helpers, and exported prototypes.
- `<assert.h>` is present but inactive.
- Build guard: `HAVE_GFC_INTEGER_2 && HAVE_GFC_INTEGER_8`.

## Integration Points
- Lowered `MINLOC` over `INTEGER(2)` arrays with 8-byte integer results lands here.
- The descriptor allocation contract is consistent with other libgfortran reductions.
- Template-generated behavior should match sibling `minloc0_8_i*` files except for type widths.

## Risks
- The masked numeric `BACK` loop shows the same likely mask/data progression issue present in sibling specializations.
- The arithmetic assumes descriptor-reported strides are trustworthy for sectioned and transposed arrays.
- Because the code is generated, a reviewer can mistake template behavior for one-off handwritten intent.

## Test/Build Signals
- `export_proto` makes the three functions part of the runtime ABI.
- Recommended coverage includes negative values, ties, masks, scalar false masks, and multidimensional strided sections.
- This specialization is only present on targets that define both the 2-byte and 8-byte integer runtime kinds.
