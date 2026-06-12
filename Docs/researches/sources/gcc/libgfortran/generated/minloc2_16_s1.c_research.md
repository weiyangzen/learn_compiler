# Research: sources/gcc/libgfortran/generated/minloc2_16_s1.c

## Purpose
This generated file implements scalar-return `MINLOC` helpers for one-dimensional character arrays stored as `GFC_UINTEGER_1`, returning an `INTEGER(16)` location. It covers the plain intrinsic, the array-mask form, and the scalar-mask form.

## Important APIs/data structures
- Exported entry points:
  - `minloc2_16_s1`
  - `mminloc2_16_s1`
  - `sminloc2_16_s1`
- Helper comparator:
  - `compare_fcn(const GFC_UINTEGER_1 *a, const GFC_UINTEGER_1 *b, gfc_charlen_type n)`
- Types and helpers:
  - `gfc_array_s1`, `gfc_array_l1`
  - `GFC_INTEGER_16` return type
  - `gfc_charlen_type len`
  - `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`
  - `GFOR_POINTER_TO_L1`, `internal_error`, `memcmp`, `memcmp_char4`

## Control flow
- `minloc2_16_s1` is a simple 1-D scan:
  - returns `0` for empty arrays,
  - computes the byte stride as descriptor stride times character length,
  - walks the elements once, keeping the 1-based index of the lexicographically smallest string.
- `back` changes tie handling between first and last equal minimum.
- `mminloc2_16_s1` first normalizes the logical mask pointer, scans for the first true mask element, and returns `0` immediately if no element is selected.
- Once seeded, the masked routine continues scanning the array and updates the tracked index when a masked-in string compares smaller, or equal when `back` is true.
- `sminloc2_16_s1` is just a scalar-mask adapter: it calls `minloc2_16_s1` when the scalar mask is absent or true, otherwise returns `0`.

## Dependencies
- Build gate: `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_16`.
- `string.h` and libgfortran’s `memcmp_char4`.
- Logical mask normalization through `GFOR_POINTER_TO_L1`.
- `internal_error` for unsupported logical mask sizes.

## Integration points
- Intended for front-end-lowered `MINLOC` calls that return a scalar location from a rank-1 character array, with location kind 16.
- Much simpler than `minloc1_*` files because it does not allocate or shape result descriptors; it returns a scalar directly.
- Shares the same character comparison helper pattern as the character `minloc1_*` files.

## Risks
- The masked routine uses a variable named `maxval` even though it tracks the current minimum; the behavior is correct, but the naming is misleading for maintenance.
- Correctness depends on the caller-supplied `len` and descriptor stride metadata.
- Unsupported logical mask sizes trigger `internal_error`, indicating this path assumes descriptor integrity.
- This file is generated, so local fixes should usually be made in the template.

## Test/build signals
- Useful signals:
  - 1-D character `MINLOC` tests returning `INTEGER(16)`,
  - tie cases with `BACK=.true.`,
  - array-mask scans with no true entries,
  - scalar false-mask cases,
  - builds on targets that actually provide `INTEGER(16)`.
