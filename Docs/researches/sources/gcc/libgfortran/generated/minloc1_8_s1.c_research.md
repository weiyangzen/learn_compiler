# Research: sources/gcc/libgfortran/generated/minloc1_8_s1.c

## Purpose
This generated libgfortran source implements `MINLOC` for character arrays whose code units are stored as `GFC_UINTEGER_1`, returning `INTEGER(8)` locations along a selected dimension. It provides the plain reduction plus array-mask and scalar-mask variants, with character comparison semantics instead of numeric sentinels.

## Important APIs/data structures
- Exported functions:
  - `minloc1_8_s1`
  - `mminloc1_8_s1`
  - `sminloc1_8_s1`
- Helper function:
  - `compare_fcn(const GFC_UINTEGER_1 *a, const GFC_UINTEGER_1 *b, gfc_charlen_type n)` compares two fixed-length character elements using `memcmp` or `memcmp_char4`.
- Key types and helpers:
  - `gfc_array_s1`, `gfc_array_i8`, `gfc_array_l1`
  - `gfc_charlen_type` for element character length
  - descriptor stride/extents/rank macros
  - `GFC_DIMENSION_SET`, `xmallocarray`
  - `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`

## Control flow
- `minloc1_8_s1` validates `DIM`, multiplies source strides by `string_len`, and allocates or validates a rank-reduced result descriptor.
- It iterates over each slice orthogonal to the reduced dimension and compares full fixed-length character elements using `compare_fcn`.
- Unlike numeric variants, there is no infinity sentinel. `minval` starts as `NULL`, and the first element becomes the current minimum; `back` controls whether equal strings replace the current winner.
- If the reduced length is zero, the routine stores `0`.
- `mminloc1_8_s1` normalizes the array mask to `LOGICAL(1)`, verifies mask extents in checked builds, scans forward to the first true mask entry to seed `minval`, then compares only masked elements. If no true mask entry exists, the result remains `0`.
- `sminloc1_8_s1` delegates to the unmasked implementation when the scalar mask is absent or true; otherwise it builds or validates the destination descriptor and fills every result element with zero.

## Dependencies
- Compile-time guards: `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_8`.
- `string.h` for `memcmp`.
- `memcmp_char4` from libgfortran for non-byte-sized character comparison fallback.
- Shared descriptor, allocation, and runtime error infrastructure.

## Integration points
- Used for front-end-lowered `MINLOC` on default-byte character arrays with an explicit `DIM`.
- Distinguished from numeric siblings by the extra `string_len` argument and lexicographic comparison helper.
- Integrates with shared mask and bounds-check support used throughout libgfortran intrinsics.

## Risks
- Character comparison correctness depends on `string_len` being passed accurately by callers.
- The `compare_fcn` fallback to `memcmp_char4` is only meaningful if the storage unit size differs from one byte, so target ABI assumptions matter.
- Masked scans seed `minval` from the first true mask entry; if generator changes disturb that initialization, all-false and first-hit behavior could regress.
- Descriptor stride multiplication by `string_len` increases sensitivity to integer overflow or wrong length metadata.

## Test/build signals
- Important signals:
  - `MINLOC` on fixed-length character arrays with `DIM`,
  - lexicographic tie cases with `BACK=.true.`,
  - array masks with no true elements,
  - false scalar masks,
  - bounds-check runs validating result shape and mask extents.
