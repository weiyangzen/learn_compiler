# Research: sources/gcc/libgfortran/generated/minval0_s4.c

## Purpose
Implements scalar `MINVAL` for `CHARACTER(KIND=4)` arrays, reducing across all dimensions and storing the result into a caller-supplied string buffer. The exported symbols are `minval0_s4`, `mminval0_s4`, and `sminval0_s4`.

## Important APIs/data structures
Uses `gfc_array_s4` source descriptors, `gfc_array_l1` mask descriptors, `gfc_charlen_type` for character length, and `index_type` arrays for generic rank traversal. `compare_fcn` selects `memcmp` or `memcmp_char4` depending on underlying unit size. The result buffer is initialized with `INITVAL` (`255`) to represent the default return when no element is selected.

## Control flow
`minval0_s4` checks that rank is positive, asserts result length equality, initializes the destination with `255`, and then walks the full descriptor space with nested-loop state encoded in `count`, `extent`, and `sstride`. It tracks the current best string by pointer and copies that string to the output at the end. `mminval0_s4` adds parallel mask traversal via `mstride`; only true mask entries participate, and the pre-filled sentinel survives when the mask selects nothing. `sminval0_s4` is a thin wrapper that either delegates or returns the `255` sentinel string for a false scalar mask.

## Dependencies
Depends on `libgfortran.h`, `<stdlib.h>`, `<string.h>`, `<assert.h>`, and `<limits.h>`. Build coverage is restricted to `HAVE_GFC_UINTEGER_4 && HAVE_GFC_UINTEGER_4`.

## Integration points
These symbols are used by the Fortran runtime when lowering scalar `MINVAL` on kind-4 character arrays, including masked forms. The caller is responsible for descriptor validity and correct character-length arguments.

## Risks
The leading comment incorrectly labels the file as “MAXLOC,” which can misdirect readers. Kind-4 character comparisons depend on correct length-scaled stride arithmetic and `memcmp_char4` semantics. Invalid logical descriptor sizes trigger `runtime_error`.

## Test/build signals
The code contains explicit rank checks, empty-extent exits, and mask-kind validation. Good regression targets are zero-size dimensions, non-contiguous character sections, all-false masks, and length-sensitive ordering behavior.
