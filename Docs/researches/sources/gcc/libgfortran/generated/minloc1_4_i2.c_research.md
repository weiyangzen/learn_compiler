# Research: sources/gcc/libgfortran/generated/minloc1_4_i2.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `INTEGER(2)` arrays, returning `INTEGER(4)` positions along a requested dimension. It implements unmasked, array-masked, and scalar-masked variants.

## Important APIs/Data Structures
- Entry points: `minloc1_4_i2`, `mminloc1_4_i2`, `sminloc1_4_i2`.
- Descriptors: `gfc_array_i2` source, `gfc_array_i4` result, `gfc_array_l1` mask, plus `index_type` arrays used as odometer state.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Numeric state: `GFC_INTEGER_2 minval`, `GFC_INTEGER_4 result`, and `result2` under `GFC_INTEGER_2_QUIET_NAN`.

## Control Flow
- `minloc1_4_i2` validates the reduction dimension, derives result extents by skipping that axis, allocates `retarray` lazily, and walks every slice with `count[]`, `sstride[]`, and `dstride[]`.
- The slice scan compares each `INTEGER(2)` candidate against the current minimum; `back` determines whether equal minima replace the existing answer.
- `mminloc1_4_i2` normalizes supported logical mask kinds to a logical(1) view, filters comparisons through the mask, and preserves the first masked position in `result2` when the quiet-NaN path is enabled.
- `sminloc1_4_i2` either forwards to `minloc1_4_i2` or writes all-zero results when the scalar mask is false.

## Dependencies
- Compiles only when `HAVE_GFC_INTEGER_2` and `HAVE_GFC_INTEGER_4` are defined.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses target macros such as `GFC_INTEGER_2_INFINITY/HUGE` and `GFC_INTEGER_2_QUIET_NAN`.

## Integration Points
- Exported for front-end lowered `MINLOC` calls in libgfortran.
- Uses the same generated control structure as other numeric variants, so type substitution is the main specialization.
- Hooks into runtime bounds checking and descriptor validation supplied by the shared library.

## Risks
- The code is template-generated, so any semantic bug likely exists in multiple nearby files.
- Mask coercion accepts only a fixed set of logical storage sizes and throws a runtime error otherwise.
- The 1-based result plus zero sentinel behavior must match the front-end's `MINLOC` contract.

## Test/Build Signals
- Build signal is the feature guard plus successful symbol export.
- Runtime checks cover invalid dimensions, return-rank mismatches, mask-size rejection, and optional extent equality checks.
- No standalone tests appear here; behavior is inferred from shared runtime coverage.
