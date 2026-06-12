# Research: sources/gcc/libgfortran/generated/maxval0_s1.c

## Purpose
Implements scalar `MAXVAL` across all elements of a `CHARACTER(kind=1)` array. The result is a single character value written into the caller-provided buffer.

## Important APIs/data structures
- Exported entry points: `maxval0_s1`, `mmaxval0_s1`, `smaxval0_s1`.
- Uses a raw result buffer `GFC_UINTEGER_1 *ret` plus explicit lengths `xlen` and `len`.
- Source descriptor type is `gfc_array_s1`; optional masks use `gfc_array_l1`.
- `compare_fcn` performs lexicographic comparison, and `INITVAL` is defined as zero for initialization.

## Control flow
- `maxval0_s1` checks that the source rank is positive, asserts matching result/source character lengths, zero-initializes the result buffer, then walks the full descriptor space with manual counters.
- The routine keeps a pointer `retval` to the best element seen so far and copies that element back into `ret` after the traversal.
- `mmaxval0_s1` adds mask normalization and only updates `retval` when the mask is true; if the mask selects nothing, the zero-initialized result remains in place.
- `smaxval0_s1` treats a false scalar mask as a request to return the initialized zero string immediately.

## Dependencies
- `libgfortran.h` for descriptor access, mask conversion, and runtime errors.
- `<string.h>`, `<assert.h>`, and `<limits.h>`.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_1) && defined(HAVE_GFC_UINTEGER_1)`.

## Integration points
- Used by lowered Fortran `MAXVAL` on character arrays when no `DIM` argument is present and a scalar result is required.
- Relies on caller-managed character result storage rather than a descriptor result array.

## Risks
- The zero string is both the initialization value and the fallback for empty/all-false masked cases, which is semantically important.
- Comparison is bytewise/code-unit based, not locale aware.
- The full-array traversal uses manual rank counters and pointer rewinds, so descriptor correctness is critical.

## Test/build signals
- No local tests exist; behavior is expected to be covered by libgfortran intrinsic tests for character `MAXVAL`.
- The generated build is active only when character-kind-1 support exists.
- High-value test cases are empty extents, all-false masks, and comparisons between zero-padded strings.
