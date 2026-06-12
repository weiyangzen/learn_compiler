# Research: sources/gcc/libgfortran/generated/maxloc0_8_i8.c

## Purpose
Implements MAXLOC for `INTEGER(8)` arrays with returned coordinates also stored in `INTEGER(8)`. It is the same-width signed specialization in the 64-bit result family.

## Important APIs/Data Structures
- Entry points: `maxloc0_8_i8`, `mmaxloc0_8_i8`, `smaxloc0_8_i8`.
- Descriptors: `gfc_array_i8` source, `gfc_array_i8` result, `gfc_array_l1` mask.
- Core state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` as `GFC_INTEGER_8`.
- Uses descriptor/runtime helpers from `libgfortran.h` for allocation, validation, and mask handling.

## Control Flow
- Performs rank validation, destination allocation, and early zero-result handling for empty extents.
- The unmasked path initializes one-based coordinates and walks the descriptor using explicit counter and stride rollback logic.
- `back` switches tie handling between first and last equal maximum.
- `maxval` bootstraps from `-GFC_INTEGER_8_INFINITY` or `(-GFC_INTEGER_8_HUGE-1)`.
- The masked worker converts the mask to `LOGICAL(1)`, only evaluates masked-in elements, and leaves a zero result if no masked element qualifies; the scalar-mask worker collapses false masks into the same zero result.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_INTEGER_8) && defined(HAVE_GFC_INTEGER_8)`.
- Depends on `libgfortran.h` and the shared generated MAXLOC template.
- Carries the template's optional `QUIET_NAN` bootstrap path.

## Integration Points
- `export_proto` exposes the specialization to libgfortran's `INTEGER(8)` MAXLOC runtime dispatch.
- Uses the standard descriptor ABI and `GFOR_POINTER_TO_L1` mask normalization contract.

## Risks
- The mechanically generated guard shows how heavily duplicated the specialization matrix is, which raises template-maintenance risk.
- Manual pointer arithmetic is easy to break if descriptor layout assumptions change.
- In unchecked configurations, malformed descriptors can produce subtle wrong answers.

## Test/Build Signals
- No file-local tests are present.
- Build inclusion is signaled by the `HAVE_GFC_*` guard pair and symbol exports.
- Rank validation, optional shape checks, and explicit zero-output cases are the only built-in correctness signals.
