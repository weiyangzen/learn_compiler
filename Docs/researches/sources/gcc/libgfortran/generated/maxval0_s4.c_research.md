# Research: sources/gcc/libgfortran/generated/maxval0_s4.c

## Purpose
Implements scalar `MAXVAL` across all elements of a `CHARACTER(kind=4)` array, writing the maximum character value into a caller-supplied result buffer.

## Important APIs/data structures
- Exported entry points: `maxval0_s4`, `mmaxval0_s4`, `smaxval0_s4`.
- Source descriptor type is `gfc_array_s4`; masks use `gfc_array_l1`.
- The result is a raw `GFC_UINTEGER_4 *ret` buffer with explicit length parameters.
- `compare_fcn` abstracts kind-4 character comparison, and `INITVAL` is zero.

## Control flow
- `maxval0_s4` validates positive rank, asserts `xlen == len`, zero-fills the result buffer, and traverses the entire multidimensional source to find the lexicographically greatest element.
- `mmaxval0_s4` follows the same traversal but only considers elements selected by the normalized logical mask.
- `smaxval0_s4` either delegates to the unmasked routine or returns the zero-filled result when the scalar mask is false.

## Dependencies
- `libgfortran.h` for descriptors, errors, mask handling, and traversal helpers.
- `<string.h>`, `<assert.h>`, `<limits.h>`.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_4) && defined(HAVE_GFC_UINTEGER_4)`.

## Integration points
- Part of the character `MAXVAL` family used when Fortran code requests a scalar result from a kind-4 character array.
- Uses caller-owned storage instead of allocating a descriptor result.

## Risks
- Kind-4 character comparison is still raw runtime storage comparison.
- A false or empty mask leaves the initialized zero string in place, which callers must interpret correctly.
- Manual counter and stride management across all ranks is easy to break if descriptor metadata is inconsistent.

## Test/build signals
- No standalone tests are embedded in the file.
- Compiles only when kind-4 character support is available.
- Regression coverage should include mask-false behavior, rank > 1 traversal, and equal-string comparison cases.
