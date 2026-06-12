# Research: sources/gcc/libgfortran/generated/maxloc0_16_s1.c

## Purpose
This generated file implements `MAXLOC` for character arrays whose storage kind is `s1`, returning `INTEGER(16)` coordinates. Unlike the numeric specializations, it compares fixed-length character elements lexicographically instead of numerically.

## Important APIs/Data Structures
- `maxloc0_16_s1`, `mmaxloc0_16_s1`, `smaxloc0_16_s1`.
- `compare_fcn`: a static helper that dispatches to `memcmp` or `memcmp_char4` depending on the underlying character unit width.
- `gfc_array_s1` source descriptor, `gfc_array_i16` result descriptor, `gfc_array_l1` mask descriptor.
- `gfc_charlen_type len`, which scales source strides so each logical element spans `len` code units.

## Control Flow
- Validates source rank, allocates a rank-length result vector if necessary, and computes character-element strides as `descriptor_stride * len`.
- Returns all-zero coordinates for empty extents.
- The unmasked implementation initializes the result to ones, keeps `maxval` as a pointer to the best element seen so far, and updates it when `compare_fcn` reports a lexicographically larger string, or an equal string when `back` is true.
- The masked implementation delegates when `mask == NULL`, otherwise normalizes mask storage, initializes the result to zeros, and only compares elements selected by the mask.
- The scalar-mask form simply delegates when the scalar mask is absent/true or zeroes the result when false.

## Dependencies
- `libgfortran.h`, `<stdlib.h>`, `<string.h>`, `<assert.h>`, and `<limits.h>`.
- `memcmp_char4`, `runtime_error`, `xmallocarray`, bounds helpers, and logical-mask normalization support.

## Integration Points
- Used by compiler-generated `MAXLOC` lowering for character arrays, with the caller supplying the element length.
- The `HAVE_BACK_ARG` macro keeps the generated interface aligned with the runtime’s chosen `MAXLOC` calling convention.

## Risks
- Lexicographic ordering depends on bytewise or character-unit comparison rather than locale-aware collation.
- Stride scaling by `len` must stay consistent with descriptor semantics; mistakes would corrupt element addressing.
- Mask/result shape checks remain conditional on bounds-check settings.
- Character comparison semantics differ materially from numeric `MAXLOC`, so template changes must preserve this specialization’s custom comparator path.

## Test/Build Signals
- Build-gated by `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_16`.
- No local self-tests exist; expected validation comes from libgfortran character `MAXLOC` regressions covering masking, element length, and `back` tie handling.
