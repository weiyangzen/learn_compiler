# Research: sources/gcc/libgfortran/generated/maxloc0_8_i2.c

## Purpose
Implements MAXLOC for `INTEGER(2)` arrays with returned subscripts stored in `INTEGER(8)`. It is the 16-bit signed source specialization in the 64-bit result family.

## Important APIs/Data Structures
- Entry points: `maxloc0_8_i2`, `mmaxloc0_8_i2`, `smaxloc0_8_i2`.
- Descriptors: `gfc_array_i2` source, `gfc_array_i8` destination, `gfc_array_l1` array mask.
- State: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` as `GFC_INTEGER_2`.
- Uses descriptor/runtime helpers from `libgfortran.h` for allocation, validation, and mask normalization.

## Control Flow
- Ensures positive rank, allocates result storage if absent, and returns zeros when any extent is empty.
- The unmasked path initializes one-based result coordinates and iterates the array manually with counter and stride rollback logic.
- `back` toggles tie-breaking from first maximum to last maximum.
- Signed bootstrap uses `-GFC_INTEGER_2_INFINITY` or `(-GFC_INTEGER_2_HUGE-1)`.
- The masked worker normalizes the mask to `LOGICAL(1)`, ignores false positions, and preserves a zero result when no masked element wins; the scalar-mask worker bypasses scanning completely when the scalar mask is false.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_INTEGER_2) && defined(HAVE_GFC_INTEGER_8)`.
- Depends on `libgfortran.h` and the shared generated MAXLOC template.
- Carries the template's optional `QUIET_NAN` bootstrap branch.

## Integration Points
- `export_proto` exposes the specialization to libgfortran's 64-bit-result MAXLOC dispatch table.
- Relies on the common descriptor ABI and runtime logical-mask conversion helper.

## Risks
- The only substantive change from the 32-bit-result specialization is the destination ABI, so drift between paired files is possible during maintenance.
- Manual multidimensional traversal is compact but brittle if descriptor assumptions change.
- Bounds/mask-shape validation is optional at runtime.

## Test/Build Signals
- No local tests are embedded.
- The `HAVE_GFC_*` guards and symbol exports are the build signals.
- Rank validation, optional extent checks, and explicit zero-result paths are the only correctness signals in the file.
