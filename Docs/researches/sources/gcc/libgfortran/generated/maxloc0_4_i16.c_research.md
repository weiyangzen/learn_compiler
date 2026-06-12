# Research: sources/gcc/libgfortran/generated/maxloc0_4_i16.c

## Purpose
Implements MAXLOC for `INTEGER(16)` arrays, returning the winning subscripts in `INTEGER(4)` form. The file is one generated specialization in libgfortran's MAXLOC matrix and covers unmasked, array-masked, and scalar-masked calls.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_i16`, `mmaxloc0_4_i16`, `smaxloc0_4_i16`.
- Descriptors: `gfc_array_i16` source, `gfc_array_i4` result, `gfc_array_l1` mask.
- Core state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` as `GFC_INTEGER_16`.
- Helper surface: descriptor macros, `xmallocarray`, `runtime_error`, bounds helpers, and `GFOR_POINTER_TO_L1`.

## Control Flow
- Verifies a positive source rank, allocates the result descriptor if needed, and returns zeros for empty extents.
- The unmasked worker initializes destination subscripts to one, then manually iterates the multidimensional descriptor and updates on `>` or `>=` depending on `back`.
- `maxval` uses `-GFC_INTEGER_16_INFINITY` when available, otherwise `(-GFC_INTEGER_16_HUGE-1)` as the starting floor.
- The masked worker delegates to the unmasked function when no mask descriptor is supplied; otherwise it normalizes logical mask storage, zero-initializes the result, and only accepts positions where the mask element is true.
- The scalar-mask entrypoint is a thin wrapper that either reuses the unmasked scan or writes an all-zero result vector.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_INTEGER_16) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h` and the common generated-template include set.
- Inherits the template's optional `QUIET_NAN` bootstrap path, although the actual comparison domain is integer data.

## Integration Points
- `export_proto` exposes the specialization to the runtime's MAXLOC dispatcher for `INTEGER(16)` input arrays.
- Uses the standard libgfortran descriptor ABI for rank, stride, extent, and mask compatibility.

## Risks
- Returning subscripts in `INTEGER(4)` limits the result ABI even though the data elements are `INTEGER(16)`.
- Generated pointer arithmetic is easy to regress if the underlying template changes.
- Bounds/mask-shape validation is conditional on `compile_options.bounds_check`.

## Test/Build Signals
- No direct tests are embedded here.
- The `HAVE_GFC_*` preprocessor guard pair is the build-time signal that this specialization should exist on a target.
- Rank checks, optional bounds checks, and zero-result handling are the only in-file correctness safeguards.
