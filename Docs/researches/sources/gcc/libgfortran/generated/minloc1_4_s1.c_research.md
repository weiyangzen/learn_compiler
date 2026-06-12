# Research: sources/gcc/libgfortran/generated/minloc1_4_s1.c

## Purpose
Generated libgfortran implementation of `MINLOC` for character arrays stored as `gfc_array_s1`, returning `INTEGER(4)` positions along a selected dimension. The file contains unmasked, array-masked, and scalar-masked entry points.

## Important APIs/Data Structures
- Entry points: `minloc1_4_s1`, `mminloc1_4_s1`, `sminloc1_4_s1`.
- Descriptors: `gfc_array_s1` source, `gfc_array_i4` result, `gfc_array_l1` mask, and `index_type` arrays for extents, counts, and strides.
- Character comparison helper: `compare_fcn`, which uses `memcmp` for 1-byte characters and `memcmp_char4` as the alternate wide-character path.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.

## Control Flow
- `minloc1_4_s1` validates `DIM`, derives the result shape without the reduced axis, allocates `retarray` if needed, and iterates all outer slices with a manual odometer loop.
- String traversal multiplies array strides by `string_len`, so each comparison operates on whole elements rather than bytes; `back` switches ties from first lexicographic minimum to last.
- `mminloc1_4_s1` normalizes array masks to logical(1), searches for the first true mask element to seed the comparison, and returns zero when a slice has no true mask bits.
- `sminloc1_4_s1` delegates to the unmasked function when the scalar mask is absent or true, and otherwise fills every result entry with zero.

## Dependencies
- Compiles only when `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_4` are defined.
- Depends on `libgfortran.h`, `<string.h>`, and `<assert.h>`.
- Relies on `gfc_charlen_type` and `memcmp` or `memcmp_char4` for lexical ordering.

## Integration Points
- Exported for front-end lowered `MINLOC` calls on character data with 4-byte result indices.
- Shares the same generated descriptor-walking template as the numeric variants, but substitutes `compare_fcn` for scalar `<` comparisons.
- Uses shared runtime bounds checking and descriptor validation from libgfortran.

## Risks
- Character ordering is defined by raw element storage comparison, so descriptor mistakes in `string_len` or stride metadata are high impact.
- The `compare_fcn` fallback to `memcmp_char4` is subtle and platform-sensitive for non-1-byte character storage paths.
- Zero remains the masked-out sentinel and positive results are 1-based locations.

## Test/Build Signals
- Build signal is the feature guard plus export of the three entry points.
- Runtime checks cover invalid dimensions, result-rank mismatches, logical mask-size validation, and optional equal-extent verification.
- The file has no standalone tests.
