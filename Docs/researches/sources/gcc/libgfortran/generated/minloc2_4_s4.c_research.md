# Research: sources/gcc/libgfortran/generated/minloc2_4_s4.c

## Purpose
This source implements the generated scalar `MINLOC` helper for one-dimensional wide-character arrays, returning an `INTEGER(4)` location. It is the `CHARACTER(KIND=4)` counterpart to `minloc2_4_s1.c`.

## Important APIs/data structures
- Exported routines:
  - `minloc2_4_s4`
  - `mminloc2_4_s4`
  - `sminloc2_4_s4`
- Comparison helper:
  - `compare_fcn(const GFC_UINTEGER_4 *a, const GFC_UINTEGER_4 *b, gfc_charlen_type n)`
- Runtime types/helpers:
  - `gfc_array_s4`, `gfc_array_l1`
  - `GFC_INTEGER_4`
  - `gfc_charlen_type`
  - descriptor extent/stride/size macros
  - `GFOR_POINTER_TO_L1`, `internal_error`, `memcmp`, `memcmp_char4`

## Control flow
- `minloc2_4_s4` is a direct 1-D scan that returns `0` for empty arrays and otherwise tracks the lexicographically smallest fixed-length wide-character element.
- The per-element stride is descriptor stride times character length, and `back` controls tie replacement.
- `mminloc2_4_s4` normalizes mask storage, finds the first true mask entry as the seed candidate, returns `0` if none exists, and then scans the remaining masked elements for better minima.
- `sminloc2_4_s4` is a thin wrapper that either delegates to the base scan or returns `0` immediately for a false scalar mask.

## Dependencies
- Compile-time macros: `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_4`.
- `string.h`, `memcmp_char4`, and libgfortran descriptor/mask helpers.
- Optional logical-16 support widens accepted mask kinds.

## Integration points
- Used by lowered `MINLOC` expressions over rank-1 `CHARACTER(KIND=4)` arrays when the position result is kind 4.
- Shares its structure with the rest of the `minloc2_*` scalar-return family.
- Integrates with common logical mask normalization and descriptor access conventions in libgfortran.

## Risks
- Wide-character comparison relies on the ABI and correct `len` propagation.
- The masked routine’s `maxval` name does not match its actual minimum-tracking role.
- Returning `INTEGER(4)` can be a range constraint for very large arrays.
- As generated code, local edits risk divergence from the template source.

## Test/build signals
- Useful signals:
  - scalar `MINLOC` over `CHARACTER(KIND=4)` arrays,
  - tie behavior with `BACK`,
  - array masks with zero or sparse matches,
  - scalar false-mask returns,
  - builds that exercise wide-character support paths.
