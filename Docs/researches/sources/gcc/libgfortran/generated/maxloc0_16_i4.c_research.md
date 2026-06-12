# Research: sources/gcc/libgfortran/generated/maxloc0_16_i4.c

## Purpose
This file provides the generated `MAXLOC` runtime for `INTEGER(4)` arrays, returning the selected coordinates as `INTEGER(16)`. It implements the normal array case, array-valued mask case, and scalar logical mask shortcut.

## Important APIs/Data Structures
- `maxloc0_16_i4`, `mmaxloc0_16_i4`, `smaxloc0_16_i4`.
- `gfc_array_i4` for source data and `gfc_array_i16` for the output location vector.
- Local traversal state arrays: `count`, `extent`, `sstride`, and for masked scans `mstride`.
- Runtime helpers `bounds_iforeach_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `xmallocarray`.

## Control Flow
- Determines rank and allocates a 1-D result descriptor sized to that rank when necessary.
- Returns a zero vector if any source extent is empty.
- Unmasked traversal initializes the output to all ones, seeds `maxval` to the most negative `INTEGER(4)` fallback, then scans the full descriptor using `count[]` as a multidimensional cursor.
- `back` controls whether equal maxima overwrite the stored position; `back=.false.` keeps the first maximum, `back=.true.` keeps the last.
- `mmaxloc0_16_i4` converts arbitrary logical mask kinds to `LOGICAL(1)` addressing, starts with a zero result, and ignores unselected elements.
- `smaxloc0_16_i4` is a wrapper: true or absent scalar mask delegates, false scalar mask returns zeros.

## Dependencies
- `libgfortran.h` and `<assert.h>`.
- Runtime descriptor helpers, bounds helpers, `runtime_error`, and `xmallocarray`.

## Integration Points
- Used by compiler-generated lowering of `MAXLOC` on default-width signed integers when the requested result kind is 16 bytes.
- Template-consistent with the other numeric `maxloc0_16_*` generated files.

## Risks
- The traversal logic is generic rather than vectorized, so correctness depends entirely on descriptor metadata and the generated counter update code.
- Shape checks are conditional on runtime bounds-check settings.
- Logical mask normalization accepts only a small set of storage widths and aborts otherwise.
- Any fix must usually be applied at the generator/template level to avoid family drift.

## Test/Build Signals
- Requires `HAVE_GFC_INTEGER_4` and `HAVE_GFC_INTEGER_16`.
- No local test harness exists; expected coverage comes from libgfortran intrinsic tests spanning masked and unmasked `MAXLOC`.
