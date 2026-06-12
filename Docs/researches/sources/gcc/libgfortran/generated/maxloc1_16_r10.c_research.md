# Research: sources/gcc/libgfortran/generated/maxloc1_16_r10.c

## Purpose
Implements the dimension-reducing libgfortran `MAXLOC` specialization for `REAL(KIND=10)` input with 16-byte result indices. It returns the maximal 1-based location along a selected dimension for every remaining slice and supports masks plus `BACK`.

## Important APIs/Data Structures
- Exported entry points are `maxloc1_16_r10`, `mmaxloc1_16_r10`, and `smaxloc1_16_r10`.
- `gfc_array_i16` is the return descriptor, `gfc_array_r10` is the source descriptor, and `gfc_array_l1` is the optional array mask.
- The reduction dimension is passed through `const index_type *pdim`.
- Core helpers include `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `runtime_error`, and `compile_options.bounds_check`.

## Control Flow
The core path zero-bases and validates `pdim`, computes the reduced-dimension length and stride, and builds outer-loop stride/extent tables for the remaining dimensions. It allocates or validates the reduced-rank result descriptor and returns early when any retained extent is zero. For each slice, the inner scan initializes `maxval` from `-INFINITY` or `-HUGE`, optionally performs a first-hit bootstrap when `GFC_REAL_10_QUIET_NAN` is available, and then updates the result index with `>` or `>=` depending on `back`. The masked routine advances a normalized logical mask alongside the source and uses `0` when no masked element participates in a slice. The scalar-mask routine delegates on true or null masks and otherwise fills the result array with zeros.

## Dependencies
Depends on `libgfortran.h` and `assert.h`. Compilation requires `HAVE_GFC_REAL_10` and `HAVE_GFC_INTEGER_16`, with optional branches for `GFC_REAL_10_INFINITY`, `GFC_REAL_10_HUGE`, `GFC_REAL_10_QUIET_NAN`, and `HAVE_GFC_LOGICAL_16`.

## Integration Points
Used by compiler-generated `MAXLOC` reductions on kind-10 real arrays when the result index kind is 16. It must remain ABI-compatible with libgfortran’s reduced-rank descriptors and mask semantics.

## Risks
NaN bootstrap behavior is subtle and differs from integer and character variants. Reduced-rank shape construction plus manual slice traversal creates multiple opportunities for off-by-one or stride rollback errors. Generated duplication means any semantic change must stay synchronized across real-kind siblings.

## Test/Build Signals
There is no local test harness. Strong signals are successful gated compilation, runtime tests over NaN-containing slices and empty masks, and bounds-check-enabled runs that verify return-shape and mask-extent validation.
