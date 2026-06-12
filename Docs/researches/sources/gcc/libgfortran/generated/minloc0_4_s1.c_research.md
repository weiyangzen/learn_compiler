# Research: sources/gcc/libgfortran/generated/minloc0_4_s1.c

## Purpose
- This generated file implements full-array `MINLOC` for `CHARACTER(KIND=1)` arrays and returns one-based coordinates as `INTEGER(4)`.
- It exports `minloc0_4_s1`, `mminloc0_4_s1`, and `sminloc0_4_s1`; all three take an explicit `gfc_charlen_type len` because element comparison depends on character length.

## Important APIs/Data Structures
- `gfc_array_s1 *array` describes character storage backed by `GFC_UINTEGER_1`.
- `gfc_array_i4 *retarray` is the rank-sized output descriptor for `GFC_INTEGER_4` coordinates.
- `compare_fcn(const GFC_UINTEGER_1 *a, const GFC_UINTEGER_1 *b, gfc_charlen_type n)` encapsulates lexicographic comparison using `memcmp` or `memcmp_char4`.
- `sstride[]` is scaled by `len`, so pointer advances move by whole fixed-length character elements rather than scalar code units.

## Control Flow
- The routines validate rank, allocate or verify the result descriptor, and return zeros for empty extents.
- `minloc0_4_s1` keeps `minval` as a pointer to the current winning character element and updates it when `compare_fcn` reports a smaller lexical value. `back` uses `<=` rather than `<` to choose the last equal string.
- `mminloc0_4_s1` checks mask extents, normalizes logical mask storage, and only compares elements with true mask entries.
- `sminloc0_4_s1` handles scalar-mask semantics by delegating when the scalar is true and writing zeros when it is false.

## Dependencies
- `libgfortran.h` provides descriptor access, logical-mask conversion, allocation/runtime helpers, and `memcmp_char4`.
- `<stdlib.h>`, `<string.h>`, `<assert.h>`, and `<limits.h>` are pulled in by the character template; `memcmp` is the active extra dependency.
- The file is built only when `HAVE_GFC_UINTEGER_1 && HAVE_GFC_INTEGER_4` is available.

## Integration Points
- Lowered `MINLOC` over `CHARACTER(KIND=1)` arrays with default integer result kind uses these symbols.
- The explicit `len` argument is part of the ABI contract for character reductions and distinguishes these routines from numeric siblings.
- This file belongs to the same generator family as `minloc0_4_s4.c`, differing primarily in storage width and comparison helper selection.

## Risks
- `minval` is stored as a pointer into the source array rather than a copied value, so the routine assumes the source buffer remains stable for the duration of the call.
- Correctness depends on `sstride[n] * len` matching the descriptor’s character layout; any generator mismatch between element strides and byte strides would miscompare strings.
- Binary lexical comparison via `memcmp`/`memcmp_char4` must remain aligned with Fortran character ordering expectations.

## Test/Build Signals
- `export_proto` exposes all three character-specific entry points.
- Useful tests should cover equal strings with `BACK=.TRUE.`, masked comparisons, varying `len`, empty extents, and non-contiguous descriptors.
- The presence of `compare_fcn` and the extra `len` parameter is the clearest build-time signal that this is a character specialization rather than a numeric one.
