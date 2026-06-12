# Research: sources/gcc/libgfortran/generated/maxloc0_8_m1.c

## Purpose
Implements MAXLOC for unsigned `INTEGER(1)` arrays with result coordinates stored in `INTEGER(8)`. It is the 64-bit-result analogue of the byte-unsigned specialization.

## Important APIs/Data Structures
- Entry points: `maxloc0_8_m1`, `mmaxloc0_8_m1`, `smaxloc0_8_m1`.
- Descriptors: `gfc_array_m1` source, `gfc_array_i8` destination, `gfc_array_l1` array mask.
- State: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` of type `GFC_UINTEGER_1`.
- Uses descriptor/runtime helpers from `libgfortran.h` including mask kind normalization.

## Control Flow
- Validates rank, allocates destination storage if absent, and returns zeros for empty extents.
- The unmasked worker initializes destination coordinates to one and scans the descriptor through explicit counter/stride updates.
- `back` determines whether equal maxima update the stored location.
- For unsigned data, `maxval` falls back to `0` when no `GFC_UINTEGER_1_INFINITY` macro exists.
- `mmaxloc0_8_m1` treats `mask == NULL` as a request for the unmasked path, otherwise converts the mask to `LOGICAL(1)`, skips false mask entries, and leaves the result zeroed if nothing is selected; `smaxloc0_8_m1` returns zeros immediately for a false scalar mask.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_UINTEGER_1) && defined(HAVE_GFC_INTEGER_8)`.
- Depends on `libgfortran.h` and the generated MAXLOC template.
- Carries the optional `QUIET_NAN` bootstrap branch from the template.

## Integration Points
- Published with `export_proto` for libgfortran's 64-bit-result unsigned MAXLOC dispatch.
- Uses the common descriptor ABI and the runtime's logical-mask normalization helper.

## Risks
- Unsigned bootstrap semantics differ from signed/real files, which matters when comparing generated specializations.
- The algorithm is template-duplicated and manually iterates descriptor storage, making maintenance errors broad and subtle.
- Bounds checking is optional, so unchecked callers must supply consistent descriptors.

## Test/Build Signals
- No standalone tests are visible in the file.
- The `HAVE_GFC_*` guard pair and exported symbols are the build signals.
- Rank checks, optional bounds/mask extent checks, and explicit zero-result behavior are the local correctness indicators.
