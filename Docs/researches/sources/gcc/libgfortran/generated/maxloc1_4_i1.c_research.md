# Research: sources/gcc/libgfortran/generated/maxloc1_4_i1.c

## Purpose
This generated file implements `MAXLOC` for `gfc_array_i1` source arrays and `gfc_array_i4` location results. It is the signed `INTEGER(1) -> INTEGER(4)` specialization for dimensional reduction with optional `BACK`, array-mask, and scalar-mask behavior.

## Important APIs/data structures
- `maxloc1_4_i1(...)` performs the unmasked reduction.
- `mmaxloc1_4_i1(...)` reduces only over true elements of a logical mask array.
- `smaxloc1_4_i1(...)` handles scalar logical masks and zero-fills the result when false.
- `gfc_array_i1` and `gfc_array_i4` descriptors, plus local `count`, `extent`, `sstride`, `dstride`, and `mstride`, encode traversal state.

## Control flow
The plain reducer validates `DIM`, computes the reduced extent and stride, allocates a rank-minus-one result descriptor when needed, and then scans each slice along the reduced axis. It seeds `maxval` from `-GFC_INTEGER_1_INFINITY` when available or from `(-GFC_INTEGER_1_HUGE - 1)` otherwise, returns zero for empty reductions, and writes the one-based index of the maximum value. `BACK` switches comparisons between `>=` and `>`. The masked reducer either delegates to `maxloc1_4_i1` for a null mask or normalizes the mask to logical-kind-1 storage, checks extents under bounds checking, finds the first masked-in candidate, and continues comparisons only where `*msrc` is true. The scalar-mask wrapper delegates for null/true masks and otherwise constructs the result shape and fills every destination element with zero.

## Dependencies
The implementation depends on `libgfortran.h` and `assert.h`, and is compiled only when `HAVE_GFC_INTEGER_1` and `HAVE_GFC_INTEGER_4` are defined. Runtime services include `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`. The generated template also contains `GFC_INTEGER_1_QUIET_NAN` branches, although those macros are typically absent for integer kinds.

## Integration points
`export_proto(...)` publishes `maxloc1_4_i1`, `mmaxloc1_4_i1`, and `smaxloc1_4_i1` as libgfortran entry points. GCC can lower `MAXLOC` on `INTEGER(1)` arrays directly to these symbols when the result kind is `INTEGER(4)`.

## Risks
The generated integer template shares logic with real variants, so dormant conditional code such as `QUIET_NAN` handling can obscure the actual control flow. Rank-reduced descriptor construction is duplicated three times across plain, masked, and scalar-mask paths. Mask-byte stride handling must stay consistent with logical descriptor layout. Tie handling for `BACK` is subtle and must be preserved exactly.

## Test/build signals
This file builds only when both integer kinds exist. No local tests are embedded. Good regression signals include negative values near the signed minimum, equal maxima with both `BACK` settings, all-false masks, empty reductions, and preallocated result arrays checked under `compile_options.bounds_check`.
