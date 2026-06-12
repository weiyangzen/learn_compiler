# Research: sources/gcc/libgfortran/generated/minloc0_8_s1.c

## Purpose
This generated libgfortran runtime file implements the CHARACTER(kind=1)-based `MINLOC` intrinsic variant that returns an `INTEGER(8)` location vector for the global minimum across the full array. It exports the plain reducer `minloc0_8_s1`, the array-mask reducer `mminloc0_8_s1`, and the scalar-mask wrapper `sminloc0_8_s1`.

## Important APIs/data structures
- `gfc_array_s1`, `gfc_array_i8`, and `gfc_array_l1` descriptors carry source, result, and mask metadata.
- `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DESCRIPTOR_EXTENT` drive rank-aware traversal.
- `GFC_DIMENSION_SET` and `xmallocarray` allocate and shape the return vector when `retarray->base_addr == NULL`.
- `compare_fcn` dispatches to `memcmp` or `memcmp_char4` for lexicographic string comparison over `len` code units.
- `bounds_iforeach_return` and `bounds_equal_extents` provide optional runtime shape validation under `compile_options.bounds_check`.

## Control flow
- `minloc0_8_s1` validates positive rank, allocates a rank-1 result vector if needed, computes per-dimension strides scaled by character length, and returns an all-zero vector if any extent is non-positive.
- It initializes the result vector to all ones, then performs a manual multidimensional walk with `count[]` and `base` pointer rewinding at dimension boundaries.
- During traversal, `minval` starts as `NULL`; each element updates the saved location when it is the first element seen or compares smaller than the current minimum. `back` switches tie handling from first minimum (`<`) to last minimum (`<=`).
- `mminloc0_8_s1` normalizes the logical mask storage to `LOGICAL(1)`, traverses source and mask in lockstep, and only updates the result when `*mbase` is true. The destination is initialized to zeros so an all-false mask yields the Fortran no-match result.
- `sminloc0_8_s1` is a fast wrapper: if the scalar mask is absent or true it delegates to `minloc0_8_s1`; otherwise it only allocates/validates the result shape and fills the vector with zeros.

## Dependencies
- `libgfortran.h` for descriptor macros, runtime helpers, exported prototype macros, and numeric types.
- `<string.h>` for `memcmp`.
- `<stdlib.h>`, `<assert.h>`, and `<limits.h>` are included for support and template consistency.

## Integration points
- Called by front-end generated code for whole-array `MINLOC` on CHARACTER(kind=1) arrays with `INTEGER(8)` results.
- Relies on libgfortran descriptor conventions and compile-time feature guards `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_8`.
- Shares behavior contracts with sibling generated files for other character kinds and result widths.

## Risks
- Correctness depends on descriptor stride and extent metadata being valid; the manual pointer arithmetic has no internal recovery path.
- Character comparison semantics are delegated to raw memory comparison helpers, so any mismatch between storage encoding and expected collation would surface here.
- Mask normalization rejects unsupported logical element sizes with `runtime_error("Funny sized logical array")`.
- Generated template code means fixes likely need to happen in the generator source, not by patching this file alone.

## Test/build signals
- Presence of `#if defined (HAVE_GFC_UINTEGER_1) && defined (HAVE_GFC_INTEGER_8)` shows the file is compiled only on targets supporting both element and result types.
- Runtime checks cover rank validity, return-shape compatibility, and mask extent equality when bounds checking is enabled.
- Observable edge cases worth exercising are empty extents, all-false masks, `back=.true.` tie resolution, and lexicographic comparison of equal-prefix strings.
