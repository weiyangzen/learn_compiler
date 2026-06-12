# Research: sources/gcc/libgfortran/generated/maxloc2_4_s1.c

## Purpose
Implements scalar `MAXLOC` for rank-1 `CHARACTER(kind=1)` arrays, returning the winning position as `INTEGER(4)`.

## Important APIs/data structures
- Exported entry points: `maxloc2_4_s1`, `mmaxloc2_4_s1`, `smaxloc2_4_s1`.
- Works with `gfc_array_s1` source descriptors and optional `gfc_array_l1` masks.
- `compare_fcn` delegates to `memcmp` or `memcmp_char4`.
- Uses `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DESCRIPTOR_STRIDE_BYTES` for linear traversal.

## Control flow
- `maxloc2_4_s1` returns `0` on empty extent and otherwise scans the sole dimension, updating `ret` whenever a larger string is found.
- `back` changes equal-maximum handling from first occurrence to last occurrence.
- `mmaxloc2_4_s1` first finds the first true mask entry, uses that element as the initial maximum, then continues the masked scan.
- `smaxloc2_4_s1` converts a scalar false mask directly to `0`.

## Dependencies
- `libgfortran.h` for descriptors, logical-mask normalization, and `internal_error`.
- `<stdlib.h>`, `<string.h>`, `<assert.h>`.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_1) && defined(HAVE_GFC_INTEGER_4)`.

## Integration points
- Supports lowered Fortran `MAXLOC` for a character vector where the caller wants a scalar `INTEGER(4)` result.
- Matches the generated symbol/export pattern used across libgfortran intrinsic specializations.

## Risks
- Result semantics depend on low-level character representation and bytewise comparison.
- The masked loop manually tracks both element and mask pointers; mismatched mask descriptors would be hazardous.
- `internal_error` indicates unsupported logical storage kinds are considered fatal runtime issues.

## Test/build signals
- No file-local tests exist.
- Compilation depends on character-kind-1 and integer-kind-4 support macros.
- Useful signals include empty arrays, all-false masks, and `back` tie-breaking.
