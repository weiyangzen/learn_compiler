# Research: sources/gcc/libgfortran/generated/maxloc1_4_i4.c

## Purpose
This file provides the `INTEGER(4) -> INTEGER(4)` `MAXLOC` specialization in libgfortran. It reduces `gfc_array_i4` inputs along a requested dimension and returns one-based maximum locations, with support for `BACK`, logical array masks, and scalar logical masks.

## Important APIs/data structures
- `maxloc1_4_i4(...)` is the plain reduction entry point.
- `mmaxloc1_4_i4(...)` applies a logical array mask.
- `smaxloc1_4_i4(...)` handles scalar logical masks.
- Both source and destination use `gfc_array_i4`, but the destination rank is one less than the source rank.
- Descriptor-driven iteration uses `count`, `extent`, `sstride`, `dstride`, and `mstride`.

## Control flow
The unmasked path validates `DIM`, computes the source slice shape, and either allocates the destination descriptor or validates the provided one. It then iterates through every outer slice and reduces along the chosen dimension, seeding `maxval` with the smallest representable `GFC_INTEGER_4` value and updating `result` when it sees a larger candidate or an equal candidate under `BACK=.TRUE.`. Empty reduced extents write zero. The masked path reuses the unmasked implementation when there is no mask; otherwise it normalizes mask storage, verifies mask extents against the source under bounds checking, and ignores false mask entries. The scalar-mask path is a wrapper that delegates on true masks and otherwise fills the entire result with zeros.

## Dependencies
This translation unit includes `libgfortran.h` and `assert.h` and is compiled only when `HAVE_GFC_INTEGER_4` is available for both source and result kinds. It uses `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`. The shared generator also emits dormant `GFC_INTEGER_4_QUIET_NAN` branches.

## Integration points
`export_proto(...)` exposes `maxloc1_4_i4`, `mmaxloc1_4_i4`, and `smaxloc1_4_i4` as part of the libgfortran runtime ABI. Because both element and location kinds are four bytes here, this is likely one of the more common integer `MAXLOC` specializations selected by lowered Fortran code.

## Risks
Commonness increases the impact of any template defect in this variant. Since source and destination share the same scalar kind name, it is easy for humans reading stack traces to confuse element values with location values. The rank-minus-one descriptor contract remains the main structural hazard. Nondefault logical mask kinds still depend on correct pointer normalization.

## Test/build signals
Build success depends on the single kind guard and successful compilation into libgfortran. There is no file-local test code. Regression tests should emphasize ties, negative minima, null masks vs array masks, false scalar masks, and descriptor shape mismatches under bounds-checking mode.
