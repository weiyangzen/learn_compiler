# Research: sources/gcc/libgfortran/generated/maxloc1_8_s1.c

## Purpose
Implements generated `MAXLOC` runtime helpers for `CHARACTER(kind=1)` arrays when the result index array uses `INTEGER(8)`. This is the rank-reducing form: it reduces along `DIM`, returning an array of positions for the maximum string in each slice.

## Important APIs/data structures
- Exported entry points: `maxloc1_8_s1`, `mmaxloc1_8_s1`, `smaxloc1_8_s1`.
- Uses `gfc_array_s1` for the source descriptor, `gfc_array_i8` for the destination descriptor, and `gfc_array_l1` for logical mask descriptors.
- `compare_fcn` abstracts string comparison via `memcmp` or `memcmp_char4`.
- Descriptor macros from `libgfortran.h` drive rank, extent, stride, allocation, and bounds checking: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`.

## Control flow
- `maxloc1_8_s1` validates `DIM`, computes the output shape by removing that dimension, allocates `retarray` if needed, then walks every surviving slice with manual counter/stride arrays.
- Inside each slice, it scans the reduced dimension, updates the current best string, and stores a 1-based position. `back` changes tie-breaking from first maximum to last maximum.
- `mmaxloc1_8_s1` adds mask normalization through `GFOR_POINTER_TO_L1`, finds the first true masked element in each slice, and returns `0` when no element in the slice is selected.
- `smaxloc1_8_s1` is the scalar-mask wrapper. If the scalar mask is false, it still validates/allocates the result shape and fills every destination element with `0`.

## Dependencies
- `libgfortran.h` for descriptors, allocation, error reporting, mask normalization, and bounds helpers.
- `<string.h>` and `<assert.h>` for comparison support and generated-template assertions.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_1) && defined(HAVE_GFC_INTEGER_8)`.

## Integration points
- Called from Fortran `MAXLOC` lowering for character arrays with explicit `DIM`.
- Depends on runtime descriptor conventions used across libgfortran intrinsics.
- `export_proto` exposes the generated symbols to the rest of the runtime library.

## Risks
- String ordering is bytewise/runtime-character-unit ordering, so semantics depend on the exact character representation.
- Shape/stride arithmetic is manual; wrong descriptor inputs can misroute traversal.
- False scalar masks allocate and zero-fill results rather than skipping work, which matters for callers expecting shaped outputs.
- Bounds checking is conditional on `compile_options.bounds_check`, so some misuse is caught only in checking builds.

## Test/build signals
- No standalone test logic is present; confidence comes from libgfortran intrinsic coverage and descriptor-aware runtime tests.
- The file is generated code and only compiles when the integer-8 and character-kind-1 feature macros are enabled.
- Presence of masked and scalar-mask wrappers indicates the build should exercise unmasked, array-mask, and scalar-mask call paths.
