# Research: sources/gcc/libgfortran/generated/maxloc1_8_s4.c

## Purpose
Implements generated `MAXLOC` helpers for `CHARACTER(kind=4)` arrays with `INTEGER(8)` result positions. It reduces across one dimension and produces an output array whose rank is one less than the input.

## Important APIs/data structures
- Exported entry points: `maxloc1_8_s4`, `mmaxloc1_8_s4`, `smaxloc1_8_s4`.
- Source descriptor type is `gfc_array_s4`; result descriptor type is `gfc_array_i8`.
- `compare_fcn` selects `memcmp` or `memcmp_char4` for lexicographic comparison over `string_len` code units.
- Uses descriptor metadata arrays (`count`, `extent`, `sstride`, `dstride`, `mstride`) to flatten multidimensional traversal.

## Control flow
- `maxloc1_8_s4` converts `DIM` to zero-based form, validates it, computes the reduced-rank output shape, allocates output storage if necessary, and iterates slice by slice.
- For each slice, it tracks the best string pointer and writes a 1-based index into the `INTEGER(8)` result. `back` makes equal maxima prefer the later element.
- `mmaxloc1_8_s4` normalizes the mask descriptor to logical-kind-1 access, scans for the first true masked element, and returns `0` for slices with no active mask entries.
- `smaxloc1_8_s4` handles scalar masks by delegating on true and otherwise allocating/validating the result shape before filling all positions with `0`.

## Dependencies
- `libgfortran.h` for descriptors, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, and `GFOR_POINTER_TO_L1`.
- `<string.h>` and `<assert.h>`.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_4) && defined(HAVE_GFC_INTEGER_8)`.

## Integration points
- Serves the Fortran runtime implementation of `MAXLOC` on kind-4 character arrays with `DIM` present.
- Follows the same descriptor allocation and validation protocol used by other generated reduction intrinsics in `libgfortran/generated`.

## Risks
- Kind-4 characters are compared through raw runtime storage ordering, not locale-aware collation.
- Manual rank-reduction bookkeeping means descriptor mismatches can surface as incorrect output shapes or traversal bugs.
- The masked variant depends on correct mask extents and mask-kind normalization.
- Scalar false-mask behavior is explicit zero-fill, which callers must interpret as “no location selected.”

## Test/build signals
- No local tests are embedded; this file relies on higher-level libgfortran intrinsic tests.
- Build inclusion depends on both character-kind-4 and integer-kind-8 availability macros.
- The presence of `back`, array-mask, and scalar-mask paths suggests regression coverage should include tie-breaking and empty-mask slices.
