# Research: sources/gcc/libgfortran/generated/maxloc2_16_s1.c

## Purpose
Implements the rank-1 scalar `MAXLOC` helper for `CHARACTER(kind=1)` arrays, returning a single `INTEGER(16)` position. This is the scalar-location form rather than the reduced-array form.

## Important APIs/data structures
- Exported entry points: `maxloc2_16_s1`, `mmaxloc2_16_s1`, `smaxloc2_16_s1`.
- Uses `gfc_array_s1` for the source descriptor and `gfc_array_l1` for mask descriptors.
- `compare_fcn` compares strings over the provided character length.
- Reads only the first array dimension via `GFC_DESCRIPTOR_EXTENT(array, 0)` and `GFC_DESCRIPTOR_STRIDE(array, 0)`.

## Control flow
- `maxloc2_16_s1` handles the unmasked rank-1 scan: it returns `0` for empty input, otherwise walks the single dimension and tracks the best 1-based position.
- `back` changes tie handling so equal maxima can update the stored position on later matches.
- `mmaxloc2_16_s1` normalizes the mask kind, searches for the first true mask element to seed the maximum, and returns `0` if the mask selects nothing.
- `smaxloc2_16_s1` is a scalar-mask adapter that either delegates to the main routine or returns `0`.

## Dependencies
- `libgfortran.h` for descriptor macros, mask conversion, and `internal_error`.
- `<stdlib.h>`, `<string.h>`, and `<assert.h>` from the generated template.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_1) && defined(HAVE_GFC_INTEGER_16)`.

## Integration points
- Used by Fortran `MAXLOC` when the source is effectively rank 1 and the caller expects a scalar integer-kind-16 result.
- Shares the same character comparison helper pattern as other character-valued reduction generators.

## Risks
- Ordering is raw storage comparison, not language-level collation beyond libgfortran’s chosen byte/code-unit semantics.
- The masked loop advances both `src` and `mbase` manually; bad strides or extents would corrupt selection.
- `internal_error` on unsupported logical sizes makes mask ABI assumptions explicit.

## Test/build signals
- The file has no standalone harness; validation depends on runtime intrinsic tests that cover rank-1 character `MAXLOC`.
- Compilation is feature-gated by availability of character-kind-1 and integer-kind-16 support.
- Coverage should include empty arrays, all-false masks, and `back=.true.` tie cases.
