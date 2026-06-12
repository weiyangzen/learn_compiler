# Research: sources/gcc/libgfortran/generated/maxloc1_4_r4.c

## Purpose
This generated file is the `REAL(4) -> INTEGER(4)` `MAXLOC` specialization in libgfortran. It computes dimensional maximum locations for `gfc_array_r4` inputs and returns one-based locations in `gfc_array_i4`, supporting `BACK`, logical array masks, and scalar logical masks.

## Important APIs/data structures
- `maxloc1_4_r4(...)` performs the plain reduction.
- `mmaxloc1_4_r4(...)` performs the logical array-mask reduction.
- `smaxloc1_4_r4(...)` handles scalar logical masks.
- `gfc_array_r4` and `gfc_array_i4` descriptors provide all shape, stride, and storage metadata.
- Internal traversal state uses `count`, `extent`, `sstride`, `dstride`, and `mstride`.

## Control flow
The unmasked reducer validates `DIM`, computes the reduced-axis stride and length, and allocates or validates the destination descriptor. It then visits each outer slice, initializes `maxval` from `-GFC_REAL_4_INFINITY` or `-GFC_REAL_4_HUGE`, and records the one-based location of the best value. Ties choose the first maximum by default and the last maximum when `BACK=.TRUE.` by changing the comparison from `>` to `>=`. Empty reductions return zero. The masked reducer either delegates to the plain path for a null mask or normalizes the logical mask to `GFC_LOGICAL_1`, checks source/mask extents when requested, and scans only masked-in elements. The scalar-mask reducer delegates for null or true masks and otherwise zero-fills the destination.

## Dependencies
The file includes `libgfortran.h` and `assert.h`, and is compiled only under `HAVE_GFC_REAL_4` and `HAVE_GFC_INTEGER_4`. It uses `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`. `GFC_REAL_4_QUIET_NAN` branches specialize reduction behavior in NaN-containing scans.

## Integration points
The runtime exports `maxloc1_4_r4`, `mmaxloc1_4_r4`, and `smaxloc1_4_r4`. This is a likely hot-path specialization because it matches common `REAL(4)` usage with default-sized location results.

## Risks
Because this specialization is probably common, any template regression here would have broad user impact. NaN handling, `BACK` tie behavior, and mask conversion all sit in small conditional branches that are easy to disturb during generator maintenance. Result-shape correctness depends on the rank-minus-one descriptor contract shared across all variants.

## Test/build signals
The file has no standalone test harness and depends on the kind guard for build participation. Strong regression signals would include NaN-containing inputs, equal maxima with both `BACK` settings, all-false masks returning zero, empty dimensions, and caller-allocated result descriptors under bounds checking.
