# Research: sources/gcc/libgfortran/generated/minloc1_4_r4.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `REAL(4)` arrays, returning `INTEGER(4)` positions along a selected dimension. The file provides unmasked, array-masked, and scalar-masked entry points.

## Important APIs/Data Structures
- Entry points: `minloc1_4_r4`, `mminloc1_4_r4`, `sminloc1_4_r4`.
- Descriptors: `gfc_array_r4` source, `gfc_array_i4` result, `gfc_array_l1` mask, and `index_type` arrays for extents and strides.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Floating-point state: `GFC_REAL_4 minval`, `GFC_INTEGER_4 result`, and `result2` in the masked path under `GFC_REAL_4_QUIET_NAN`.

## Control Flow
- `minloc1_4_r4` validates `DIM`, computes the lower-rank result descriptor, allocates `retarray` lazily, and iterates all outer slices with a manual counter loop.
- The inner reduction scans the requested dimension by descriptor stride, seeding from `GFC_REAL_4_INFINITY` or `HUGE`, and applies `back` to equal-minimum tie handling.
- `mminloc1_4_r4` coerces supported logical masks to logical(1), restricts the search to masked elements, and returns zero when a slice contains no true mask entries.
- `sminloc1_4_r4` short-circuits to the unmasked path for true or absent scalar masks and otherwise zero-fills the result descriptor.

## Dependencies
- Compiles only under `HAVE_GFC_REAL_4` and `HAVE_GFC_INTEGER_4`.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses `GFC_REAL_4_INFINITY/HUGE` and optional `GFC_REAL_4_QUIET_NAN` feature macros.

## Integration Points
- Exported for front-end lowered `MINLOC` calls on default real arrays.
- Shares the same generated reduction logic as the other numeric specializations, which keeps ABI and semantic behavior uniform.
- Integrates with runtime bounds checking and descriptor validation provided by libgfortran.

## Risks
- Floating-point NaN behavior is controlled by target macros and can differ across platforms.
- The result remains a 1-based `INTEGER(4)` index, with zero reserved for masked-out slices.
- Template-generated duplication makes any semantic fix a cross-file maintenance problem.

## Test/Build Signals
- Build signal is the feature guard and export of the three entry points.
- Runtime checks cover invalid `DIM`, incorrect result rank, logical mask-size rejection, and optional extent verification.
- No standalone tests are defined in the file.
