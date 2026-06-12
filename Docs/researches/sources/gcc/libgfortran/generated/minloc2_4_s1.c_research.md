# Research: sources/gcc/libgfortran/generated/minloc2_4_s1.c

## Purpose
This generated file implements the scalar-return `MINLOC` runtime helper for one-dimensional byte-character arrays, returning an `INTEGER(4)` location. It provides unmasked, array-mask, and scalar-mask entry points for the character intrinsic case.

## Important APIs/data structures
- Exported functions:
  - `minloc2_4_s1`
  - `mminloc2_4_s1`
  - `sminloc2_4_s1`
- Helper comparator:
  - `compare_fcn(const GFC_UINTEGER_1 *a, const GFC_UINTEGER_1 *b, gfc_charlen_type n)`
- Key types/APIs:
  - `gfc_array_s1`, `gfc_array_l1`
  - `GFC_INTEGER_4`
  - `gfc_charlen_type`
  - descriptor extent/stride/size helpers
  - `GFOR_POINTER_TO_L1`, `internal_error`, `memcmp`, `memcmp_char4`

## Control flow
- `minloc2_4_s1` returns `0` for empty arrays and otherwise performs a single forward scan over the rank-1 descriptor.
- Each element stride is `GFC_DESCRIPTOR_STRIDE(array,0) * len`, because the source is fixed-length character data.
- The first element seeds the current minimum, and later elements replace it when lexicographically smaller, or equal when `back` is true.
- `mminloc2_4_s1` first converts the logical mask representation to `LOGICAL(1)` access, searches for the first true mask entry, and returns `0` if the mask selects nothing.
- It then scans the remaining masked elements and updates the current best index according to the same lexicographic comparison and `back` policy.
- `sminloc2_4_s1` simply returns `minloc2_4_s1(...)` when the scalar mask is absent or true, else `0`.

## Dependencies
- Build gate: `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_4`.
- `string.h` plus libgfortran `memcmp_char4`.
- Mask normalization and descriptor access from `libgfortran.h`.

## Integration points
- Used for front-end-lowered scalar `MINLOC` on rank-1 character arrays when the result kind is 4.
- Shares the same character comparison strategy as the `s1` character array-return specialization, but without multidimensional result descriptor logic.
- Array-mask handling aligns with the broader libgfortran intrinsic mask conventions.

## Risks
- The masked path’s `maxval` variable name is misleading and could confuse future readers.
- Lexicographic correctness depends on accurate character length and stride metadata.
- Unsupported logical mask widths trigger `internal_error`, which assumes descriptor corruption rather than recoverable user error.
- Returning `INTEGER(4)` positions limits the representable index range relative to the `*_16_*` variants.

## Test/build signals
- Important checks:
  - scalar character `MINLOC` returning `INTEGER(4)`,
  - `BACK` tie semantics,
  - all-false and sparse array masks,
  - false scalar-mask behavior,
  - long arrays near 32-bit index limits where relevant.
