# Research: sources/gcc/libgfortran/generated/maxloc1_4_s1.c

## Purpose
This generated file implements `MAXLOC` over character arrays stored as `gfc_array_s1`, returning `INTEGER(4)` indices. It supports the plain reduction, array-mask reduction, and scalar-mask wrapper for single-byte character elements compared lexicographically.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_4_s1`, `mmaxloc1_4_s1`, `smaxloc1_4_s1`.
- Comparison helper: `compare_fcn(const GFC_UINTEGER_1 *, const GFC_UINTEGER_1 *, gfc_charlen_type)`, which uses `memcmp` for 1-byte storage and `memcmp_char4` as the generic fallback path.
- Array descriptors: `gfc_array_s1` for character data, `gfc_array_i4` for results, `gfc_array_l1` for array masks.
- Character-specific inputs: `gfc_charlen_type string_len`; source and slice strides are multiplied by `string_len`.
- Shared descriptor/runtime helpers: `GFC_DESCRIPTOR_*`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.

## Control Flow
- `maxloc1_4_s1` validates `DIM`, computes reduced-shape extents, allocates or validates the result descriptor, then iterates over every slice perpendicular to the reduced dimension.
- Within each slice, it compares fixed-length character records via `compare_fcn`. `maxval` starts as `NULL`, so the first element always seeds the current maximum; afterward `back` chooses between strict and non-strict lexical comparison.
- `mmaxloc1_4_s1` delegates to the plain reducer when `mask == NULL`. Otherwise it converts the mask to logical-1 addressing, finds the first true mask entry to seed `maxval`, then continues lexical comparisons only across masked-in elements.
- `smaxloc1_4_s1` bypasses the data scan when the scalar mask is false and writes zeros to the entire result. When the scalar mask is absent or true, it forwards directly to `maxloc1_4_s1`.

## Dependencies
- Includes `libgfortran.h`, `<string.h>`, and `<assert.h>`.
- Compiles only when `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_4` are defined.
- Depends on libgfortran string comparison support, descriptor metadata, allocation, mask conversion, and runtime error handling.

## Integration Points
- Used by front-end lowering of character `MAXLOC` where the result kind is `INTEGER(4)` and the source storage kind is `s1`.
- Integrates with the caller-provided `string_len`, which determines record width for stride arithmetic and lexical comparison.
- Array-mask and scalar-mask entry points map directly to Fortran `MASK=` semantics.

## Risks
- Character correctness depends on `string_len` and descriptor strides matching the actual storage layout; a mismatch would compare the wrong byte ranges.
- Lexical comparison is raw-storage based (`memcmp`/`memcmp_char4`), not locale aware.
- As generated code, structural bugs would likely affect other string MAXLOC variants as well.

## Test/Build Signals
- Exported symbols are declared with `export_proto(...)`.
- The implementation validates `DIM`, return-rank/extent expectations, and array-mask shape compatibility when bounds checking is enabled.
- There is no file-local test harness; the main build signals are the compile-time kind guards and the explicit runtime checks in the reduction paths.
