# Research: sources/gcc/libgfortran/generated/maxloc1_16_i1.c

## Purpose
Implements the dimension-reducing libgfortran `MAXLOC` specialization for `INTEGER(KIND=1)` input with 16-byte result indices. It computes the maximal location along a caller-supplied dimension, returning an array whose rank is one less than the source rank, and it also supports array masks, scalar masks, and `BACK`.

## Important APIs/Data Structures
- Exported routines are `maxloc1_16_i1`, `mmaxloc1_16_i1`, and `smaxloc1_16_i1`.
- `gfc_array_i16` is the return descriptor, `gfc_array_i1` is the source descriptor, and `pdim` selects the reduced dimension.
- Optional masking uses `gfc_array_l1`, normalized via `GFOR_POINTER_TO_L1`.
- Key helpers include `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `runtime_error`, and `compile_options.bounds_check`.

## Control Flow
The core routine converts `pdim` to zero-based form, validates that it lies within the source rank, and computes `len` and `delta` for the reduced dimension. It then builds collapsed stride and extent tables for the remaining dimensions, allocates or validates the reduced-rank result descriptor, and returns early on zero-sized outputs. The outer loop walks every slice orthogonal to `dim`; the inner loop scans along `dim`, initializing the signed-integer sentinel from `-INFINITY` or `-HUGE-1` and updating the 1-based result index with `>` or `>=` depending on `back`. The masked version adds parallel mask traversal and writes `0` if no element in a slice is selected. The scalar-mask wrapper delegates when the scalar mask is true or absent and otherwise zero-fills the whole result.

## Dependencies
Depends on `libgfortran.h` and `assert.h`. Compilation is guarded by `HAVE_GFC_INTEGER_1` and `HAVE_GFC_INTEGER_16`, with optional branches for `GFC_INTEGER_1_INFINITY`, `GFC_INTEGER_1_QUIET_NAN`, and `HAVE_GFC_LOGICAL_16`.

## Integration Points
Used for compiler-lowered `MAXLOC(array, dim=..., kind=16)` on 1-byte integer arrays. It must preserve the libgfortran descriptor ABI for reduced-rank temporaries and mask semantics.

## Risks
The zero-based `dim` rewrite and collapsed-stride setup are easy places for off-by-one errors. The generated `QUIET_NAN` scaffolding on integer kinds is unusual and could hide template complexity. Noncontiguous slices and empty-mask slices depend on exact stride and early-zero behavior.

## Test/Build Signals
There is no embedded unit test. Useful evidence comes from compilation with the required kind guards, runtime tests over multiple `dim` values and `BACK` settings, and bounds-check runs that validate return-shape and mask-extent checking.
