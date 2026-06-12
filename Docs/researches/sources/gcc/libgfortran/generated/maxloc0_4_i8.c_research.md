# Research: sources/gcc/libgfortran/generated/maxloc0_4_i8.c

## Purpose
Implements MAXLOC for `INTEGER(8)` arrays while storing the returned coordinate vector in `INTEGER(4)`. It is the 64-bit signed source specialization for the 32-bit result family.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_i8`, `mmaxloc0_4_i8`, `smaxloc0_4_i8`.
- Descriptors: `gfc_array_i8` input, `gfc_array_i4` result, `gfc_array_l1` array mask.
- Traversal state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` of type `GFC_INTEGER_8`.
- Helper API surface comes from `libgfortran.h`, including descriptor accessors, allocation, bounds checking, and mask normalization.

## Control Flow
- Rejects rank-0 arrays, allocates the result vector lazily, and returns zeros if the descriptor shows any empty dimension.
- The unmasked worker initializes subscripts to one and performs explicit multidimensional iteration, updating when a larger value is found or when `back` requests last-tie behavior.
- `maxval` is seeded from `-GFC_INTEGER_8_INFINITY` or `(-GFC_INTEGER_8_HUGE-1)`.
- The masked worker delegates to the unmasked function if `mask == NULL`; otherwise it converts the logical mask to `LOGICAL(1)`, scans only true mask positions, and leaves the result zeroed when nothing matches.
- The scalar-mask wrapper avoids scanning entirely when the scalar mask is false.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_INTEGER_8) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h` and the common generated include set.
- Includes the template's optional `QUIET_NAN` bootstrap path.

## Integration Points
- Exported through `export_proto` for the libgfortran MAXLOC specialization table.
- Uses the common array descriptor ABI and the runtime's `LOGICAL(1)` mask normalization convention.

## Risks
- Subscripts are truncated to the `INTEGER(4)` ABI even though the data path uses `INTEGER(8)` elements.
- Generated code duplication increases the chance of broad semantic regressions.
- Descriptor corruption can break the manual stride rollback loop in non-obvious ways.

## Test/Build Signals
- No direct test hooks are embedded in this file.
- The `HAVE_GFC_*` guard pair and exported symbols signal whether the specialization is built on a target.
- Rank checks, optional bounds checks, and explicit zero-output behavior are the only in-file correctness signals.
