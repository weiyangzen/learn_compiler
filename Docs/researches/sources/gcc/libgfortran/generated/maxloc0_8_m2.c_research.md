# Research: sources/gcc/libgfortran/generated/maxloc0_8_m2.c

## Purpose
Implements MAXLOC for unsigned `INTEGER(2)` arrays with returned coordinates in `INTEGER(8)`. It is the 16-bit unsigned source specialization in the 64-bit result family.

## Important APIs/Data Structures
- Entry points: `maxloc0_8_m2`, `mmaxloc0_8_m2`, `smaxloc0_8_m2`.
- Descriptors: `gfc_array_m2` source, `gfc_array_i8` destination, `gfc_array_l1` array mask.
- Working state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` as `GFC_UINTEGER_2`.
- Uses the usual descriptor/runtime helper set from `libgfortran.h`.

## Control Flow
- Performs rank validation, lazy destination allocation, and early zero-result handling for empty extents.
- The unmasked worker initializes the destination to one-based coordinates and scans the descriptor manually.
- `back` chooses whether equal maxima overwrite the saved location.
- Unsigned bootstrap starts from `0` when no `GFC_UINTEGER_2_INFINITY` macro is available.
- The masked worker converts array masks to `LOGICAL(1)`, scans only true positions, and preserves a zero destination if no masked element qualifies; the scalar-mask worker bypasses scanning when the scalar mask is false.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_UINTEGER_2) && defined(HAVE_GFC_INTEGER_8)`.
- Depends on `libgfortran.h` and the generated MAXLOC template.
- Includes the template's optional `QUIET_NAN` bootstrap branch.

## Integration Points
- `export_proto` exposes the specialization to libgfortran's 64-bit-result unsigned MAXLOC dispatch.
- Uses the shared descriptor ABI and standard mask kind normalization path.

## Risks
- The only real specialization differences are the unsigned source type and result ABI, which makes cross-file drift easy to miss.
- Manual counter/stride rollback is dense generated logic that depends on trustworthy descriptor metadata.
- Optional bounds checking means some ABI misuse is only caught in checked builds.

## Test/Build Signals
- No file-local tests are present.
- The `HAVE_GFC_*` guard pair and exported symbols are the observable build signals.
- Rank validation, optional shape checks, and explicit zero-result behavior are the only embedded correctness signals.
