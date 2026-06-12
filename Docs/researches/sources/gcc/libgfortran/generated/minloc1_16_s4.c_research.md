# Research: sources/gcc/libgfortran/generated/minloc1_16_s4.c

## Purpose
Generated libgfortran implementation of the transformational `MINLOC` intrinsic for character arrays stored as `gfc_array_s4`, returning `INTEGER(16)` locations along a selected dimension. The file provides unmasked, array-masked, and scalar-masked entry points.

## Important APIs/Data Structures
- Entry points: `minloc1_16_s4`, `mminloc1_16_s4`, `sminloc1_16_s4`.
- Descriptors: `gfc_array_s4` input, `gfc_array_i16` result, `gfc_array_l1` mask, and `index_type` scratch arrays for extents, counts, and strides.
- Character comparison helper: `compare_fcn`, which dispatches to `memcmp` or `memcmp_char4` and takes `gfc_charlen_type string_len`.
- Runtime helpers from `libgfortran.h`: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.

## Control Flow
- `minloc1_16_s4` validates `DIM`, computes the result shape by removing that axis, allocates `retarray` on demand, then walks all remaining slices with an odometer-style `count[]` loop.
- For each slice, it scans the reduced dimension in `delta = stride * string_len` steps and updates the 1-based result index when `compare_fcn` finds a smaller element; `back` switches ties from first minimum to last minimum.
- `mminloc1_16_s4` normalizes array-mask storage to logical(1), verifies mask extents when bounds checking is enabled, and returns zero when no mask element in a slice is true.
- `sminloc1_16_s4` delegates to the unmasked path when the scalar mask is absent or true, and otherwise fills the whole result array with zeros.

## Dependencies
- Compiles only when `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_16` are defined.
- Depends on `libgfortran.h`, `<string.h>`, and `<assert.h>`.
- Relies on runtime character helpers, especially `memcmp_char4`, for wide-character lexical ordering.

## Integration Points
- Exported with `export_proto(...)` for libgfortran's ABI-level `MINLOC` support.
- Intended for front-end lowered calls where the result kind is 16-byte integer and the source element kind is 4-byte character.
- Shares the same generated reduction template as sibling `minloc1_*` files, so behavior changes usually need coordinated regeneration.

## Risks
- Character ordering depends on raw storage comparison and `string_len`-scaled strides; mistakes in descriptor metadata can corrupt comparisons.
- The `INTEGER(16)` result kind is less common than `INTEGER(4)`, so platform support mismatches are a practical integration risk.
- Zero is the sentinel for "no masked element matched", while successful indices are 1-based; callers must preserve that convention.

## Test/Build Signals
- Build signal is gated by the feature macros and successful export of the three entry points.
- Runtime safety signals come from `DIM` validation, return-rank checks, optional bounds checking, and mask-size validation.
- The file is generated code and does not contain a standalone unit test harness.
