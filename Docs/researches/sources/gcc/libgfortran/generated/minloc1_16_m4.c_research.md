# Research: sources/gcc/libgfortran/generated/minloc1_16_m4.c

## Purpose
This generated file handles dimension-wise `MINLOC` for `UNSIGNED INTEGER(4)` arrays, returning `INTEGER(16)` indices. It exports `minloc1_16_m4`, `mminloc1_16_m4`, and `sminloc1_16_m4`.

## Important APIs/data structures
- `gfc_array_m4` is the source descriptor type, read as `const GFC_UINTEGER_4 *`.
- Result and mask descriptors use `gfc_array_i16` and `gfc_array_l1`.
- Reduced-rank traversal state is stored in descriptor-derived extent and stride arrays.
- Sentinel initialization uses `GFC_UINTEGER_4_INFINITY` or `GFC_UINTEGER_4_HUGE`.

## Control flow
- `minloc1_16_m4` validates and removes the requested dimension from the output shape, allocates the result if needed, and then iterates over every orthogonal slice.
- The slice scan compares unsigned 4-byte values to find the minimum position, returning zero for zero-length reductions.
- `back` switches tie behavior between first and last equal minimum.
- `mminloc1_16_m4` adds a logical array mask and returns zero when a slice has no masked-in elements.
- `sminloc1_16_m4` implements the scalar-mask fast path by delegating or zero-filling without reading source data.

## Dependencies
- `libgfortran.h` for descriptor APIs, runtime errors, allocation, mask conversion, and branch prediction helpers.
- `<assert.h>` is included by the template.

## Integration points
- Used by libgfortran when lowering `MINLOC` on unsigned 32-bit integer arrays with 128-bit integer results.
- Designed to work with general array descriptors, including non-contiguous slices.
- Behavior is template-synchronized with the other `minloc1_16_*` instantiations.

## Risks
- The manual state machine for slice iteration depends on correctly computed extents after dimension removal.
- Unsupported logical mask element sizes abort at runtime rather than falling back.
- As generated code, local divergence from sibling files is more likely a generator defect than intentional specialization.

## Test/build signals
- Compile guard: `HAVE_GFC_UINTEGER_4 && HAVE_GFC_INTEGER_16`.
- Test targets should include zero-length reductions, false scalar masks, masked-out slices, and tie resolution under `back`.
- Bounds-check-enabled runs can validate preallocated return-array extent handling.
