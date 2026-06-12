# Research: sources/gcc/libgfortran/generated/maxloc2_8_s4.c

## Purpose
Implements scalar `MAXLOC` for rank-1 `CHARACTER(kind=4)` arrays with an `INTEGER(8)` result.

## Important APIs/data structures
- Exported entry points: `maxloc2_8_s4`, `mmaxloc2_8_s4`, `smaxloc2_8_s4`.
- Operates on `gfc_array_s4` source descriptors and `gfc_array_l1` masks.
- `compare_fcn` abstracts the element comparison over the provided character length.
- Uses first-dimension extent/stride metadata only, because this specialization is for scalar location results on vectors.

## Control flow
- `maxloc2_8_s4` returns `0` for empty input, otherwise linearly scans the vector and updates the winning 1-based position.
- `mmaxloc2_8_s4` converts masks to logical-kind-1 pointers, seeds from the first true mask entry, and then performs masked comparisons.
- `smaxloc2_8_s4` short-circuits a false scalar mask to `0`.

## Dependencies
- `libgfortran.h`, `<stdlib.h>`, `<string.h>`, `<assert.h>`.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_4) && defined(HAVE_GFC_INTEGER_8)`.

## Integration points
- Used by the Fortran runtime for vector `MAXLOC` on kind-4 characters with an 8-byte integer result kind.
- Fits into the same generated export surface as the other `maxloc2_*` helpers.

## Risks
- Raw code-unit comparison may not align with higher-level textual expectations.
- The helper assumes a correctly shaped mask descriptor and valid logical storage kind.
- Result changes on equal maxima when `back` is enabled.

## Test/build signals
- No unit tests are embedded in the source.
- Build participation is controlled by the availability of kind-4 character and kind-8 integer support.
- Regression cases should include all-false masks, first/last tie-breaking, and different logical mask kinds.
