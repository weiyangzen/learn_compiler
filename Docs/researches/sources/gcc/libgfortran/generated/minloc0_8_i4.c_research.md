# Research: sources/gcc/libgfortran/generated/minloc0_8_i4.c

## Purpose
- This generated unit specializes full-array `MINLOC` for `INTEGER(4)` source arrays and emits `INTEGER(8)` location vectors.
- The runtime-visible symbols are `minloc0_8_i4`, `mminloc0_8_i4`, and `sminloc0_8_i4`.

## Important APIs/Data Structures
- `gfc_array_i4 *array` wraps `GFC_INTEGER_4` source data.
- `gfc_array_i8 *retarray` holds one coordinate per dimension as `GFC_INTEGER_8`.
- `GFC_DESCRIPTOR_RANK/STRIDE/EXTENT` and `GFC_DIMENSION_SET` are central descriptor APIs.
- `count[]`, `extent[]`, `sstride[]`, and `mstride[]` capture the current index state and pointer steps.

## Control Flow
- The entry points validate rank, allocate or verify the destination descriptor, and return zeros for empty extents.
- `minloc0_8_i4` scans the array for the minimum signed 4-byte integer value and uses `back` to decide tie-breaking.
- `mminloc0_8_i4` normalizes an element-wise logical mask and only considers masked-in positions.
- `sminloc0_8_i4` handles scalar mask semantics through delegation or zero fill.

## Dependencies
- `libgfortran.h` supplies descriptors, runtime errors, allocation helpers, mask conversion, and export annotations.
- `<assert.h>` is a template artifact.
- Compilation requires `HAVE_GFC_INTEGER_4 && HAVE_GFC_INTEGER_8`.

## Integration Points
- GCC’s Fortran lowering uses these symbols for `MINLOC` over full `INTEGER(4)` arrays when the result kind is 8-byte integer.
- The output descriptor ABI matches the rest of libgfortran’s reduction helpers, including lazy allocation.
- The file should be evaluated together with sibling `minloc0_8_i*`, `minloc0_8_m*`, and `minloc0_8_r*` specializations because they share generator logic.

## Risks
- The masked numeric `BACK` loop still appears to move `base` without moving `mbase` inside the inner scan, which is the clearest possible correctness hazard.
- Manual pointer traversal across ranks is compact but makes debugging location errors expensive.
- Since `INTEGER(4)` is common, template regressions here could have broad runtime impact.

## Test/Build Signals
- `export_proto` marks all three helpers as ABI-visible.
- Strong regression tests should combine ties, masks, scalar masks, zero extents, and non-contiguous descriptors.
- Failures in this common specialization are a good signal for the health of the shared numeric MINLOC template.
