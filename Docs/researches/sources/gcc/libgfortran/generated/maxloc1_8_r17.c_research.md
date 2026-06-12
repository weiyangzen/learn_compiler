# Research: sources/gcc/libgfortran/generated/maxloc1_8_r17.c

## Purpose
This generated specialization handles `MAXLOC` over `REAL(17)` source arrays, producing `INTEGER(8)` indices. It follows the standard libgfortran template with unmasked, array-masked, and scalar-masked entry points.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_r17`, `mmaxloc1_8_r17`, `smaxloc1_8_r17`.
- Descriptors: `gfc_array_r17` source, `gfc_array_i8` result, `gfc_array_l1` array mask.
- Descriptor helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`.
- Runtime support: `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Local reduction state: `GFC_REAL_17 maxval`, `GFC_INTEGER_8 result`, and the shared count/stride/extent arrays.

## Control Flow
- `maxloc1_8_r17` validates the requested dimension, determines the reduced output shape, allocates or validates the destination, and scans all slices orthogonal to `DIM`.
- Each slice uses floating-point max tracking with `back`-controlled tie handling. Macro-controlled NaN support can alter the first-value acquisition path before the normal comparison loop runs.
- `mmaxloc1_8_r17` adds logical mask adaptation and optional extent checks, then reduces only masked-in values.
- `smaxloc1_8_r17` short-circuits false scalar masks by writing zeros across the output, otherwise delegating to the plain reducer.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Enabled only when `HAVE_GFC_REAL_17` and `HAVE_GFC_INTEGER_8` are present.
- Depends on libgfortran’s descriptor ABI, runtime allocation, bounds checking, mask conversion, and diagnostics.

## Integration Points
- Selected by front-end lowering for `MAXLOC` on `REAL(17)` arrays where supported by the target runtime.
- Integrates with Fortran’s `MASK=` handling through distinct array-mask and scalar-mask entry points.
- Uses the common reduced-rank output descriptor convention shared by the MAXLOC family.

## Risks
- `REAL(17)` is an uncommon target type, so portability and test coverage may be weaker than for `REAL(4)` or `REAL(8)`.
- Floating-point sentinel and NaN behavior remain macro-dependent.
- Because this file is generated, debugging should usually trace back to the generator or shared template.

## Test/Build Signals
- Export visibility is declared via `export_proto(...)`.
- Build participation is clearly gated by source/result kind macros.
- Runtime validation checks `DIM`, result shape, mask size, and mask extent compatibility, but no local tests are included.
