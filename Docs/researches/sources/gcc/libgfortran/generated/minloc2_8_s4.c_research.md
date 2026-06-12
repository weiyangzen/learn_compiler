# Research: sources/gcc/libgfortran/generated/minloc2_8_s4.c

## Purpose
Implements the generated libgfortran `MINLOC` specialization for one-dimensional `CHARACTER(KIND=4)` arrays and returns an `INTEGER(8)` position. It exports `minloc2_8_s4`, `mminloc2_8_s4`, and `sminloc2_8_s4`.

## Important APIs/data structures
The source descriptor type is `gfc_array_s4`; masks use `gfc_array_l1`. Length is passed separately as `gfc_charlen_type`, and the code uses `index_type` for extent and stride arithmetic. `compare_fcn` switches between `memcmp` and `memcmp_char4`, which matters because kind-4 character storage is not byte-wise scalar in the same way as kind-1 strings.

## Control flow
`minloc2_8_s4` rejects empty input by returning `0`, computes the stride in code units times character length, then walks the sole array dimension while keeping the current best location. `back` controls whether ties retain the first or last matching minimum. `mminloc2_8_s4` first canonicalizes logical mask storage with `GFOR_POINTER_TO_L1`, finds the first true mask element as the seed, returns `0` if nothing is selected, and then performs the same minimum comparison on the remaining masked elements. `sminloc2_8_s4` either delegates to the plain function or returns `0` for a false scalar mask.

## Dependencies
Depends on `libgfortran.h`, `<stdlib.h>`, `<string.h>`, and `<assert.h>`. It is built only when `HAVE_GFC_UINTEGER_4 && HAVE_GFC_INTEGER_8` are available.

## Integration points
These exported runtime symbols sit behind lowered Fortran `MINLOC` operations for kind-4 character arrays. The caller supplies the descriptor, character length, and optional mask in libgfortran descriptor form.

## Risks
The masked reducer again uses a local variable named `maxval` while computing a minimum, which is harmless but confusing. Any mismatch in descriptor stride units versus the passed character length would corrupt comparisons. Invalid logical mask kind sizes terminate through `internal_error`.

## Test/build signals
The file contains explicit handling for empty extent and empty masks, and its compile guard documents the supported target configurations. Strong tests are non-unit strides, kind-4 character comparisons, `back=.true.` tie behavior, and all-false masked calls.
