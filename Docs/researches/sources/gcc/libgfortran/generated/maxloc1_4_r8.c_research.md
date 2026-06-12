# Research: sources/gcc/libgfortran/generated/maxloc1_4_r8.c

## Purpose
This generated libgfortran runtime file implements `MAXLOC` reductions over `REAL(8)` arrays when the result indices are returned as `INTEGER(4)`. It covers the plain reduction (`maxloc1_4_r8`), the array-mask form (`mmaxloc1_4_r8`), and the scalar-mask wrapper (`smaxloc1_4_r8`) for reductions along a caller-specified dimension.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_4_r8`, `mmaxloc1_4_r8`, `smaxloc1_4_r8`.
- Array descriptors: `gfc_array_r8` for the source, `gfc_array_i4` for the result, `gfc_array_l1` for array masks.
- Descriptor helpers and metadata: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`.
- Runtime helpers: `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Core locals: `count[]`, `extent[]`, `sstride[]`, `dstride[]`, `mstride[]`, `len`, `delta`, `mdelta`, `rank`, `dim`.

## Control Flow
- `maxloc1_4_r8` validates `DIM`, computes the output rank as input rank minus one, normalizes negative extents to zero, allocates or validates the return descriptor, then walks every slice orthogonal to `DIM`.
- For each slice, it scans `len` elements with stride `delta`, tracking the best `GFC_REAL_8` value and 1-based index. `back` switches tie handling from `>` to `>=`. The `GFC_REAL_8_QUIET_NAN` path performs an initial scan that can accept the first comparable element before continuing normal comparisons.
- `mmaxloc1_4_r8` first handles `mask == NULL` by delegating to `maxloc1_4_r8`. Otherwise it converts the mask descriptor to logical-1 addressing, checks array/mask extents when bounds checking is enabled, and only considers elements with true mask entries.
- `smaxloc1_4_r8` delegates to the plain reducer when the scalar mask is absent or true. When the scalar mask is false, it allocates or validates the reduced-shape result and fills every destination slot with zero without reading the source array.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Compiles only when `HAVE_GFC_REAL_8` and `HAVE_GFC_INTEGER_4` are defined.
- Depends on libgfortran descriptor layout, logical-mask conversion helpers, allocation, and runtime diagnostics.

## Integration Points
- This is an ABI-level runtime helper selected by the Fortran front end for `MAXLOC(array, dim=..., back=...)` on `REAL(8)` inputs with `INTEGER(4)` results.
- `MASK=` lowering can target `mmaxloc1_4_r8` for array masks or `smaxloc1_4_r8` for scalar masks.
- The file assumes callers pass valid libgfortran descriptors and the `DIM` argument as a 1-based `index_type`.

## Risks
- The file is generated and heavily templated, so any bug in the generator would replicate across many type variants.
- Correctness depends on descriptor stride/extents being consistent; a mismatched preallocated return array triggers runtime errors, but malformed descriptors below that level would still be dangerous.
- NaN handling is macro-dependent. Behavior differs slightly depending on whether `GFC_REAL_8_QUIET_NAN` and infinity-style sentinels are available on the target.

## Test/Build Signals
- `export_proto(...)` marks all three entry points as exported runtime symbols.
- The file contains explicit runtime validation for `DIM`, return-rank mismatches, mask extent mismatches, and optional bounds checks through `compile_options.bounds_check`.
- There are no local tests in the file; confidence comes from the shared generated pattern, compile-time kind guards, and the runtime checks embedded in each entry point.
