# Research: sources/gcc/libgfortran/generated/maxloc0_4_m8.c

## Purpose
Implements MAXLOC for unsigned `INTEGER(8)` arrays while returning coordinates in `INTEGER(4)`. This is the 64-bit unsigned source specialization inside the 32-bit result family.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_m8`, `mmaxloc0_4_m8`, `smaxloc0_4_m8`.
- Descriptors: `gfc_array_m8` source, `gfc_array_i4` destination, `gfc_array_l1` array mask.
- Traversal state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` as `GFC_UINTEGER_8`.
- Uses descriptor/runtime helpers from `libgfortran.h`, including mask kind normalization.

## Control Flow
- Rejects rank-0 descriptors, allocates result storage lazily, and returns zeros for empty extents.
- Initializes the unmasked destination vector to one-based coordinates, then scans the descriptor manually and updates on larger values or equal values when `back` is true.
- The unsigned fallback floor is `0` when `GFC_UINTEGER_8_INFINITY` is not available.
- `mmaxloc0_4_m8` treats `mask == NULL` as unmasked, otherwise converts the mask to `LOGICAL(1)`, zero-initializes the result, and only considers masked-in elements.
- `smaxloc0_4_m8` never scans when the scalar mask is false and instead emits an all-zero location vector.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_UINTEGER_8) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h` and the common generated template implementation.
- Carries the optional `QUIET_NAN` bootstrap logic from the template.

## Integration Points
- `export_proto` exposes the specialization to the runtime's generated MAXLOC dispatch.
- Uses the shared libgfortran descriptor ABI for array metadata and logical mask handling.

## Risks
- Returning 32-bit subscripts for 64-bit unsigned input is expected by the ABI but is easy to misread as a mismatch.
- The manual N-dimensional traversal is terse and duplicated, so subtle regressions can be hard to isolate.
- In unchecked builds, invalid descriptors can produce bad pointer movement instead of clean failures.

## Test/Build Signals
- No direct tests are defined here.
- Build availability is expressed through the `HAVE_GFC_*` guards and symbol exports.
- Runtime correctness signals are limited to rank checks, optional bounds/mask extent checks, and explicit zero-result behavior.
