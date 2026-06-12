# Research: sources/gcc/libgfortran/generated/maxloc2_4_s4.c

## Purpose
Implements scalar `MAXLOC` for rank-1 `CHARACTER(kind=4)` arrays with an `INTEGER(4)` result index.

## Important APIs/data structures
- Exported entry points: `maxloc2_4_s4`, `mmaxloc2_4_s4`, `smaxloc2_4_s4`.
- Source descriptor type is `gfc_array_s4`; masks use `gfc_array_l1`.
- `compare_fcn` compares `len` character storage units for each element.
- Keeps traversal state in scalar temporaries because the routine only handles the first dimension.

## Control flow
- `maxloc2_4_s4` handles the unmasked scan and yields `0` on empty input.
- `mmaxloc2_4_s4` converts the mask to logical-kind-1 access, seeds the maximum from the first selected element, and skips unselected entries.
- `smaxloc2_4_s4` is a thin scalar-mask wrapper that either delegates or returns `0`.

## Dependencies
- `libgfortran.h`, plus `<stdlib.h>`, `<string.h>`, and `<assert.h>`.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_4) && defined(HAVE_GFC_INTEGER_4)`.

## Integration points
- Used by generated libgfortran dispatch for character-kind-4 `MAXLOC` on vectors.
- Shares behavior conventions with the other `maxloc2_*` scalar-return helpers.

## Risks
- Comparison is based on raw storage order for kind-4 characters.
- There is no separate shape check for the mask in this scalar rank-1 helper, so descriptor correctness is assumed.
- The `back` flag materially affects deterministic output for duplicate maxima.

## Test/build signals
- No standalone tests are embedded in the file.
- Inclusion in the build requires the kind-4 character and kind-4 integer feature macros.
- Regression coverage should include duplicate maxima, empty input, and mask normalization across logical kinds.
