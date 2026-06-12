# Research: sources/gcc/libgfortran/generated/maxloc0_4_m2.c

## Purpose
Implements MAXLOC for unsigned `INTEGER(2)` arrays with result coordinates stored in `INTEGER(4)`. The file provides all three runtime entrypoints required by libgfortran's generated MAXLOC interface.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_m2`, `mmaxloc0_4_m2`, `smaxloc0_4_m2`.
- Descriptors: `gfc_array_m2` source, `gfc_array_i4` destination, `gfc_array_l1` array mask.
- Internal state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` of type `GFC_UINTEGER_2`.
- Uses descriptor accessors, allocation, bounds helpers, and logical-mask normalization from `libgfortran.h`.

## Control Flow
- Performs rank validation, destination allocation, and early zero-result handling for empty extents.
- The unmasked worker initializes the result to one-based coordinates and iterates the array through explicit per-dimension counters.
- `back` changes tie handling from first-equal-wins to last-equal-wins.
- Because the source type is unsigned, `maxval` falls back to `0` when no infinity macro is available.
- The masked worker treats `mask == NULL` as a request for the unmasked path, otherwise converts the mask descriptor to `LOGICAL(1)` and updates the result only from masked-in elements; a false scalar mask in `smaxloc0_4_m2` returns zeros without scanning.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_UINTEGER_2) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h` and the common generated include set.
- Carries the template's optional `QUIET_NAN` bootstrap branch.

## Integration Points
- `export_proto` makes the specialization visible to the MAXLOC dispatcher for unsigned 2-byte arrays.
- Uses the standard descriptor ABI and runtime mask conversion conventions shared across libgfortran.

## Risks
- Unsigned bootstrap rules differ from signed/real specializations, which matters when comparing generated outputs across files.
- Manual multidimensional pointer updates are difficult to audit and rely on correct descriptor metadata.
- The file is template-generated, so semantic drift across specializations is a maintenance hazard.

## Test/Build Signals
- No local tests are present.
- The guard pair and exported symbols indicate build-time availability.
- Runtime checks are limited to rank validation, optional shape checks, and explicit zero-result behavior.
