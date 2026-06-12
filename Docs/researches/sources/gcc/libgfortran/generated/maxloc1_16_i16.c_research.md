# Research: sources/gcc/libgfortran/generated/maxloc1_16_i16.c

## Purpose
Implements the dimension-reducing libgfortran `MAXLOC` specialization for `INTEGER(KIND=16)` input with 16-byte result indices. It returns the 1-based maximal position along a selected dimension for every remaining slice and includes masked and scalar-mask entry points plus `BACK` tie handling.

## Important APIs/Data Structures
- Main exports are `maxloc1_16_i16`, `mmaxloc1_16_i16`, and `smaxloc1_16_i16`.
- `gfc_array_i16` is both the result descriptor type and the input descriptor type for the source array.
- The reduced dimension is selected through `const index_type *pdim`; optional array masks use `gfc_array_l1`.
- Runtime and descriptor helpers include `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `runtime_error`.

## Control Flow
The routine rewrites `pdim` to zero-based indexing, validates it against `rank - 1`, computes the scan length and stride for the reduced dimension, and collapses the other dimensions into outer-loop stride/extent tables. It then allocates or validates the reduced-rank result descriptor and exits early if any retained extent is zero. For each slice, it linearly scans the reduced dimension, bootstrapping `maxval` from `-INFINITY` or `-HUGE-1`, then updates the 1-based result index whenever `back ? >= : >` succeeds. The masked routine performs the same slice walk with a normalized logical mask and returns `0` when no masked element participates. The scalar-mask wrapper delegates on true or null masks and otherwise writes zeros over the entire result array.

## Dependencies
Depends on `libgfortran.h` and `assert.h`. Build guards require `HAVE_GFC_INTEGER_16` for both the source kind and the result kind; optional paths depend on `GFC_INTEGER_16_INFINITY`, `GFC_INTEGER_16_QUIET_NAN`, and `HAVE_GFC_LOGICAL_16`.

## Integration Points
This file services compiler-generated `MAXLOC` reductions on 16-byte integer arrays where the index result itself is also kind-16. It must match libgfortran’s reduced-rank descriptor allocation rules and bounds-check contracts.

## Risks
Because source and destination share the same elemental kind, type confusion is easy when auditing pointer arithmetic. Off-by-one errors in `dim` collapsing or outer-loop rollover would corrupt many slices. Generated duplication means any semantic fix needs to land in the template, not only this file.

## Test/Build Signals
The file has no local tests. Valuable signals are successful gated compilation, runtime coverage across all legal `dim` values, and bounds-check-enabled tests that stress masked slices, empty extents, and non-unit strides.
