# Research: sources/gcc/libgfortran/generated/maxloc0_4_s1.c

## Purpose
Implements MAXLOC for `CHARACTER(kind=1)` arrays, returning the coordinate vector in `INTEGER(4)`. It is the byte-character specialization in libgfortran's generated MAXLOC family.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_s1`, `mmaxloc0_4_s1`, `smaxloc0_4_s1`.
- Descriptors: `gfc_array_s1` source, `gfc_array_i4` result, `gfc_array_l1` array mask.
- Character comparison helper: `compare_fcn(const GFC_UINTEGER_1 *, const GFC_UINTEGER_1 *, gfc_charlen_type)`, using `memcmp` for byte characters and `memcmp_char4` in the alternate-width branch.
- Traversal state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` as a pointer to the best character element.

## Control Flow
- Validates rank, allocates the result vector lazily, and returns zeros if any extent is empty.
- Every source stride is multiplied by `len`, because each logical element occupies `len` character units.
- The unmasked worker initializes destination subscripts to one and updates them when `compare_fcn` reports a lexicographically larger element, or an equal one when `back` is true.
- `mmaxloc0_4_s1` delegates to the unmasked scan when `mask == NULL`; otherwise it converts any logical-kind mask to `LOGICAL(1)`, keeps the result zeroed until a masked-in candidate is seen, and skips false mask entries.
- `smaxloc0_4_s1` either reuses the unmasked worker or emits an all-zero result immediately for a false scalar mask.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_UINTEGER_1) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h`, `stdlib.h`, `string.h`, and `limits.h`.
- Defines `HAVE_BACK_ARG`, so all exported functions carry an explicit `back` parameter and the character length argument.

## Integration Points
- Exported via `export_proto` for libgfortran's CHARACTER(1) MAXLOC dispatch.
- Uses the common descriptor ABI plus `gfc_charlen_type len` for element width and `GFOR_POINTER_TO_L1` for array-mask normalization.

## Risks
- Character ordering is based on raw storage comparison rather than locale-aware collation.
- Correctness depends on consistent `len` and descriptor stride metadata; a mismatch changes which bytes are compared.
- The generated multidimensional iteration logic is duplicated and easy to regress template-wide.

## Test/Build Signals
- No local tests or build recipes are present.
- The `HAVE_GFC_*` guard pair and exported symbols indicate build-time activation.
- Runtime signals are rank checks, optional bounds/mask extent checks, and the explicit zero-result behavior for empty or fully masked-out scans.
