# Research: sources/gcc/libgfortran/generated/minloc0_8_m2.c

## Purpose
- This generated unit specializes full-array `MINLOC` for `UNSIGNED(2)` inputs with `INTEGER(8)` result coordinates.
- The exported symbols are `minloc0_8_m2`, `mminloc0_8_m2`, and `sminloc0_8_m2`.

## Important APIs/Data Structures
- `gfc_array_m2 *array` wraps `GFC_UINTEGER_2` source elements.
- `gfc_array_i8 *retarray` stores one-based coordinates as `GFC_INTEGER_8`.
- The generated walker uses `count[]`, `extent[]`, `sstride[]`, and `mstride[]` for position and stride tracking.
- Mask descriptors are decoded with `GFC_DESCRIPTOR_SIZE(mask)` and converted to `GFC_LOGICAL_1` addressing.

## Control Flow
- The routines validate rank, allocate or check the output descriptor, and return zeros for empty extents.
- `minloc0_8_m2` searches the unmasked array for the smallest unsigned 2-byte value; `back` makes equal minima overwrite earlier locations.
- `mminloc0_8_m2` filters candidates through the logical mask and retains an all-zero result if nothing is selected.
- `sminloc0_8_m2` implements scalar logical semantics through simple delegation or zero fill.

## Dependencies
- `libgfortran.h` is the key dependency for descriptors, runtime helpers, mask conversion, and exported prototypes.
- `<assert.h>` is included by the template.
- Compilation requires `HAVE_GFC_UINTEGER_2 && HAVE_GFC_INTEGER_8`.

## Integration Points
- These routines are the libgfortran implementation point for lowered `MINLOC` over `UNSIGNED(2)` arrays with 8-byte integer locations.
- The result descriptor is allocated lazily by the runtime when needed.
- Shared template lineage means this file’s logic should be reviewed alongside other numeric `minloc0_8_*` specializations.

## Risks
- The masked numeric `BACK` branch again appears to advance only the source pointer inside the inner loop, suggesting a possible mask-alignment bug.
- All multidimensional iteration is pointer-based and lacks local invariants beyond descriptor metadata.
- Generated code repetition can hide widespread regressions behind small-looking edits.

## Test/Build Signals
- `export_proto` exposes all three symbols.
- Valuable tests should cover mask shape checks, duplicate minima with `BACK`, false scalar masks, and sliced arrays.
- The specialization is only emitted when the matching unsigned and result integer kinds are available.
