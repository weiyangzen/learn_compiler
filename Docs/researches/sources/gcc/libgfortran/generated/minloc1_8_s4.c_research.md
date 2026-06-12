# Research: sources/gcc/libgfortran/generated/minloc1_8_s4.c

## Purpose
This source implements the generated `MINLOC` runtime specialization for character arrays stored as `GFC_UINTEGER_4` code units, returning `INTEGER(8)` locations along a reduced dimension. It is the wide-character counterpart to `minloc1_8_s1.c`.

## Important APIs/data structures
- Exported entry points:
  - `minloc1_8_s4`
  - `mminloc1_8_s4`
  - `sminloc1_8_s4`
- Local helper:
  - `compare_fcn(const GFC_UINTEGER_4 *a, const GFC_UINTEGER_4 *b, gfc_charlen_type n)`
- Key types and APIs:
  - `gfc_array_s4`, `gfc_array_i8`, `gfc_array_l1`
  - `gfc_charlen_type`
  - `memcmp`, `memcmp_char4`
  - descriptor rank/extent/stride helpers
  - `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`

## Control flow
- `minloc1_8_s4` validates the reduction dimension, scales source strides by `string_len`, and allocates or validates the rank-reduced result descriptor.
- It scans each slice orthogonal to `DIM`, comparing full fixed-length character elements via `compare_fcn` and storing the winning 1-based location.
- `back` changes tie handling from first equal minimum to last equal minimum.
- The routine uses `minval == NULL` instead of a numeric sentinel and writes `0` when the reduced extent is empty.
- `mminloc1_8_s4` converts the mask descriptor to logical-1 access, checks extents in checked builds, seeds the current minimum from the first true masked element, and compares only masked-in strings thereafter.
- `sminloc1_8_s4` delegates for true scalar masks and otherwise produces a correctly shaped all-zero result array.

## Dependencies
- Conditional compilation via `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_8`.
- `string.h` and libgfortran’s `memcmp_char4`.
- Shared libgfortran descriptors, allocation helpers, and runtime diagnostics.

## Integration points
- Used when GNU Fortran lowers `MINLOC` on wide-character arrays with a `DIM` argument and kind-8 result locations.
- Shares mask-handling and descriptor-shaping patterns with the numeric and `s1` character variants, but uses string comparison rather than numeric ordering.
- Depends on the front end to pass `string_len` for fixed-length character elements.

## Risks
- Wide-character storage and comparison semantics are ABI-sensitive.
- Wrong `string_len` or stride metadata would corrupt lexicographic traversal.
- All-false mask behavior depends on the first-true-element seeding logic remaining correct.
- Generated duplication means fixes must usually happen in the template, not this file alone.

## Test/build signals
- Useful coverage:
  - `MINLOC` over `CHARACTER(KIND=4)` arrays,
  - lexicographic ties and `BACK`,
  - mask scenarios with sparse or empty true sets,
  - scalar false-mask behavior,
  - bounds-check validation of shapes and masks.
