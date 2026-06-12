# Research: sources/gcc/libgfortran/generated/maxloc0_4_m16.c

## Purpose
Implements the unsigned `INTEGER(16)` MAXLOC specialization that returns subscripts in `INTEGER(4)`. This file is the wide-unsigned counterpart of the other generated `maxloc0_4_*` workers.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_m16`, `mmaxloc0_4_m16`, `smaxloc0_4_m16`.
- Descriptors: `gfc_array_m16` source, `gfc_array_i4` destination, `gfc_array_l1` array mask.
- Core state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` as `GFC_UINTEGER_16`.
- Uses the standard descriptor and runtime helper set from `libgfortran.h`.

## Control Flow
- Checks for positive rank, allocates destination storage on first use, and returns zeros when an extent is non-positive.
- The unmasked scan starts result coordinates at one and uses explicit counter arithmetic to traverse the N-dimensional descriptor.
- `back` switches tie resolution between first maximum and last maximum semantics.
- For the unsigned element type, `maxval` initializes from `-GFC_UINTEGER_16_INFINITY` if provided, otherwise from `0`.
- `mmaxloc0_4_m16` normalizes any logical mask kind to `LOGICAL(1)`, skips unselected elements, and leaves the zero-initialized result untouched if the mask never admits a candidate; `smaxloc0_4_m16` just selects between the unmasked scan and the zero-result path.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_UINTEGER_16) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h`, allocation helpers, and optional bounds-check support from the runtime.
- Includes the common generated bootstrap branch controlled by `GFC_UINTEGER_16_QUIET_NAN`.

## Integration Points
- Exported with `export_proto` so the runtime can bind MAXLOC calls for `gfc_array_m16`.
- Interacts with the shared array descriptor ABI and the runtime mask-normalization helper.

## Risks
- Returning 32-bit subscripts for 128-bit unsigned input is an ABI choice that can still surprise maintainers reading the file.
- The generated code is dense and non-local, so subtle changes to the template can affect every unsigned specialization at once.
- Incorrect descriptor metadata can drive invalid pointer arithmetic when bounds checks are disabled.

## Test/Build Signals
- No standalone tests are embedded.
- The `HAVE_GFC_*` guard pair and exported symbols are the primary build indicators.
- Local correctness signals are rank validation, optional bounds/mask extent checks, and all-zero output for empty or fully false masked scans.
