# Research: sources/gcc/libgfortran/generated/maxloc0_4_s4.c

## Purpose
Implements MAXLOC for `CHARACTER(kind=4)` arrays with result coordinates stored in `INTEGER(4)`. It is the wide-character counterpart of `maxloc0_4_s1.c`.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_s4`, `mmaxloc0_4_s4`, `smaxloc0_4_s4`.
- Descriptors: `gfc_array_s4` source, `gfc_array_i4` result, `gfc_array_l1` array mask.
- Character comparison helper: `compare_fcn(const GFC_UINTEGER_4 *, const GFC_UINTEGER_4 *, gfc_charlen_type)` using `memcmp` or `memcmp_char4`.
- State arrays `count[]`, `extent[]`, `sstride[]`, `mstride[]`; scalar `dstride`; and `maxval` as a pointer to the current best character element.

## Control Flow
- Performs rank validation, result allocation, and early zero-result handling for empty extents.
- Multiplies source strides by `len` so traversal advances by whole character elements rather than code units.
- The unmasked worker initializes destination coordinates to one and updates them when the new element compares greater, or greater-or-equal if `back` requests last-match tie behavior.
- `mmaxloc0_4_s4` normalizes any logical-kind array mask to `LOGICAL(1)`, zero-initializes the destination, and only compares masked-in elements; `mask == NULL` reuses the unmasked worker.
- `smaxloc0_4_s4` is the scalar-mask wrapper that either delegates or writes an all-zero coordinate vector.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_UINTEGER_4) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h`, `stdlib.h`, `string.h`, and `limits.h`.
- Defines `HAVE_BACK_ARG`, matching the character MAXLOC template that passes `back` and `len` explicitly.

## Integration Points
- Published through `export_proto` for libgfortran's wide-character MAXLOC dispatch.
- Relies on the standard descriptor ABI, `gfc_charlen_type len`, and runtime mask normalization via `GFOR_POINTER_TO_L1`.

## Risks
- Lexicographic comparison is raw storage comparison, so behavior depends on correct kind width and character representation.
- The pointer-based `maxval` representation means stale stride or length metadata can compare the wrong storage region.
- Template duplication makes fixes easy to miss across character specializations.

## Test/Build Signals
- No embedded tests are present.
- The `HAVE_GFC_*` guard pair and exported symbol definitions are the build signals.
- Runtime rank checks, optional bounds/mask extent checks, and explicit zero-result behavior are the only local correctness signals.
