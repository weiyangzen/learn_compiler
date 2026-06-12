# Research: sources/gcc/libgfortran/generated/maxloc0_8_m4.c

## Purpose
Implements MAXLOC for unsigned `INTEGER(4)` arrays with returned subscripts in `INTEGER(8)`. It is the same-width unsigned-data specialization in the 64-bit result family.

## Important APIs/Data Structures
- Entry points: `maxloc0_8_m4`, `mmaxloc0_8_m4`, `smaxloc0_8_m4`.
- Descriptors: `gfc_array_m4` source, `gfc_array_i8` result, `gfc_array_l1` array mask.
- Internal state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` of type `GFC_UINTEGER_4`.
- Uses descriptor/runtime helpers from `libgfortran.h` for allocation, validation, and mask conversion.

## Control Flow
- Checks rank, allocates the result vector on demand, and returns zeros for empty extents.
- The unmasked worker initializes one-based result coordinates and traverses the array manually with explicit counter rollback.
- `back` controls whether equal maxima replace the stored winner.
- The unsigned bootstrap uses `-GFC_UINTEGER_4_INFINITY` when available or `0` otherwise.
- `mmaxloc0_8_m4` delegates to the unmasked worker if `mask == NULL`; otherwise it normalizes the mask to `LOGICAL(1)`, scans only masked-in elements, and leaves the destination zeroed if none qualify. `smaxloc0_8_m4` reduces a false scalar mask to that same zero output.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_UINTEGER_4) && defined(HAVE_GFC_INTEGER_8)`.
- Depends on `libgfortran.h` and the shared generated MAXLOC template.
- Carries the optional `QUIET_NAN` bootstrap branch from the generator.

## Integration Points
- Exported through `export_proto` for libgfortran's unsigned 4-byte MAXLOC dispatch with 64-bit result subscripts.
- Uses the common descriptor ABI and runtime logical-mask normalization helper.

## Risks
- The unsigned bootstrap rule can be missed when comparing this file to the signed `i4` specialization.
- Generated manual pointer arithmetic is difficult to inspect and easy to regress across the specialization matrix.
- Descriptor or mask misuse is only guarded in checked runtime configurations.

## Test/Build Signals
- No standalone tests are embedded.
- The `HAVE_GFC_*` guard pair and exported symbols are the build indicators.
- Runtime rank checks, optional shape validation, and explicit zero-result handling are the only built-in correctness signals.
