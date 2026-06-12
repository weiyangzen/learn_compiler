# Research: sources/gcc/libgfortran/generated/maxloc0_4_m4.c

## Purpose
Implements MAXLOC for unsigned `INTEGER(4)` arrays, returning subscripts in `INTEGER(4)`. It is the same-width unsigned specialization in the `maxloc0_4_*` result family.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_m4`, `mmaxloc0_4_m4`, `smaxloc0_4_m4`.
- Descriptors: `gfc_array_m4` source, `gfc_array_i4` result, `gfc_array_l1` array mask.
- Working state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, `maxval` as `GFC_UINTEGER_4`.
- Runtime helpers come from `libgfortran.h`, including descriptor accessors, allocation, bounds checks, and mask normalization.

## Control Flow
- Checks rank, prepares result storage, and returns zeros for empty extents.
- The unmasked worker initializes destination coordinates to one and traverses the array with explicit counter/stride rollback logic.
- `back` selects whether equal maxima replace the current winner.
- The unsigned bootstrap uses `-GFC_UINTEGER_4_INFINITY` when available or `0` otherwise.
- The masked worker normalizes logical mask storage to `LOGICAL(1)`, only compares masked-in elements, and keeps a zero result if the mask rejects every position; the scalar-mask worker only chooses between the unmasked scan and that zero-result path.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_UINTEGER_4) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h` and the generated MAXLOC template infrastructure.
- Includes the template's optional `QUIET_NAN` startup branch.

## Integration Points
- Exported with `export_proto` for runtime dispatch of unsigned 4-byte MAXLOC operations.
- Shares the common array-descriptor and mask ABI used across libgfortran intrinsics.

## Risks
- The similarity to the signed `i4` specialization can hide the unsigned-specific bootstrap behavior.
- Generated manual iteration logic is fragile if descriptor assumptions change.
- Bounds/mask validation is conditional, so unchecked builds rely on callers to honor the ABI.

## Test/Build Signals
- No embedded tests are present.
- The `HAVE_GFC_*` guards and symbol exports are the main build signals.
- Rank checks, optional shape checks, and zero-result handling provide the only local correctness evidence.
