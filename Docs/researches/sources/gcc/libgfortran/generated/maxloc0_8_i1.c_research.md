# Research: sources/gcc/libgfortran/generated/maxloc0_8_i1.c

## Purpose
Implements MAXLOC for `INTEGER(1)` arrays with result coordinates stored in `INTEGER(8)`. It is the 64-bit result-width counterpart of `maxloc0_4_i1.c`.

## Important APIs/Data Structures
- Entry points: `maxloc0_8_i1`, `mmaxloc0_8_i1`, `smaxloc0_8_i1`.
- Descriptors: `gfc_array_i1` source, `gfc_array_i8` destination, `gfc_array_l1` array mask.
- Internal state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` as `GFC_INTEGER_1`.
- Uses the standard descriptor/runtime helper set from `libgfortran.h`.

## Control Flow
- Validates rank, allocates the destination vector when `retarray->base_addr` is null, and returns zeros for empty extents.
- The unmasked worker initializes destination subscripts to one and scans the descriptor with explicit counter and stride rollback logic.
- `back` determines whether ties keep the first maximum or replace it with the last maximum.
- The signed bootstrap uses `-GFC_INTEGER_1_INFINITY` or `(-GFC_INTEGER_1_HUGE-1)`.
- `mmaxloc0_8_i1` converts array masks to `LOGICAL(1)` and only accepts masked-in elements, while `smaxloc0_8_i1` short-circuits false scalar masks to a zero vector.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_INTEGER_1) && defined(HAVE_GFC_INTEGER_8)`.
- Depends on `libgfortran.h` and the common generated MAXLOC template.
- Carries the template's optional `QUIET_NAN` bootstrap branch.

## Integration Points
- `export_proto` exposes the specialization to libgfortran's 64-bit-result MAXLOC dispatch.
- Uses the shared descriptor ABI and mask normalization helper.

## Risks
- The wider result kind changes only the destination ABI, so readers can easily overlook that the algorithm is otherwise the same as the 32-bit-result specialization.
- Template duplication and manual multidimensional iteration remain the main maintenance risks.
- Bounds/mask validation is optional at runtime.

## Test/Build Signals
- No standalone tests are present in the file.
- Build activation is signaled by the `HAVE_GFC_*` guard pair and exported symbols.
- Rank checks, optional shape checks, and explicit zero-result paths are the only local correctness signals.
