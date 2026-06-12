# Research: sources/gcc/libgfortran/generated/maxloc0_4_i2.c

## Purpose
Implements the `INTEGER(2)` to `INTEGER(4)` MAXLOC specialization for libgfortran. It finds the maximum element location in a rank-N array and returns a rank-1 vector of 1-based subscripts.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_i2`, `mmaxloc0_4_i2`, `smaxloc0_4_i2`.
- Descriptors: `gfc_array_i2` source, `gfc_array_i4` destination, `gfc_array_l1` array mask.
- Working state: per-dimension `count[]`, `extent[]`, `sstride[]`, `mstride[]`; `dstride`; `base` and `mbase`; `maxval` of type `GFC_INTEGER_2`.
- Uses descriptor/runtime helpers from `libgfortran.h` plus allocation and bounds-check utilities.

## Control Flow
- Checks that the source rank is greater than zero, allocates the destination vector if needed, and returns zeros on empty extents.
- The unmasked path initializes destination positions to one, walks the array using explicit stride rollback, and applies `back` to choose last-vs-first tie handling.
- `maxval` starts from `-GFC_INTEGER_2_INFINITY` or `(-GFC_INTEGER_2_HUGE-1)`.
- The masked path reuses the unmasked worker when `mask == NULL`; otherwise it converts the logical mask to `LOGICAL(1)`, scans only masked-in elements, and leaves the result at zero if nothing qualifies.
- The scalar-mask wrapper either delegates to the unmasked scan or returns zeros immediately for a false scalar mask.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_INTEGER_2) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h` descriptor macros and runtime helpers.
- Includes the generated template's optional `QUIET_NAN` startup branch.

## Integration Points
- Exposed through `export_proto` for the runtime's generated MAXLOC dispatch table.
- Assumes callers provide compatible array and mask descriptors and respect the Fortran MAXLOC ABI.

## Risks
- Template duplication means any semantic fix must be propagated across many near-identical files.
- Incorrect descriptor metadata will misdrive the manual multidimensional iteration.
- Tie semantics and masked-empty behavior are correct only if callers pass the intended `back` flag and valid masks.

## Test/Build Signals
- No standalone tests appear in this source.
- The preprocessor guard pair is the main build signal for target support.
- Rank checks, optional extent/mask checks, and explicit zero-result paths provide the only local verification hooks.
