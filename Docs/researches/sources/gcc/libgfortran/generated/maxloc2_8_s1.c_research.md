# Research: sources/gcc/libgfortran/generated/maxloc2_8_s1.c

## Purpose
Implements rank-1 scalar `MAXLOC` for `CHARACTER(kind=1)` arrays, returning the location as `INTEGER(8)`.

## Important APIs/data structures
- Exported entry points: `maxloc2_8_s1`, `mmaxloc2_8_s1`, `smaxloc2_8_s1`.
- Uses `gfc_array_s1` for the array descriptor and `gfc_array_l1` for masks.
- `compare_fcn` is the local string comparator.
- Traversal uses `extent`, `sstride`, `src`, and `maxval` instead of allocating an output array descriptor.

## Control flow
- `maxloc2_8_s1` scans the first dimension, maintaining a 1-based `ret` index for the best string; empty arrays yield `0`.
- `mmaxloc2_8_s1` searches for the first true mask element before starting comparisons so that all-false masks cleanly return `0`.
- `smaxloc2_8_s1` handles scalar masks by direct delegation on true and direct `0` on false.

## Dependencies
- `libgfortran.h` for descriptor access, mask conversion, and error handling.
- `<stdlib.h>`, `<string.h>`, `<assert.h>`.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_1) && defined(HAVE_GFC_INTEGER_8)`.

## Integration points
- Supports Fortran `MAXLOC` lowering for rank-1 character arrays that choose integer kind 8 for the result.
- Uses the same generated comparison/masking idioms as the other character `MAXLOC` helpers.

## Risks
- Lexicographic comparison is implemented at the runtime storage level.
- The first-true-mask seeding logic is correct only if mask stride/extent metadata is valid.
- Duplicate maxima require `back` coverage because output changes between first and last occurrence.

## Test/build signals
- No local tests or driver code are included.
- Built only when the character-kind-1 and integer-kind-8 feature macros are enabled.
- Strong test signals include empty extent, duplicate maxima, and all-false masked inputs.
