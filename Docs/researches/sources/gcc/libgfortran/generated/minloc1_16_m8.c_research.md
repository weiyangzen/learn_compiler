# Research: sources/gcc/libgfortran/generated/minloc1_16_m8.c

## Purpose
This file implements the `UNSIGNED INTEGER(8)` version of dimension-reducing `MINLOC`, returning `INTEGER(16)` positions for each slice of the remaining dimensions. Exported entry points are `minloc1_16_m8`, `mminloc1_16_m8`, and `sminloc1_16_m8`.

## Important APIs/data structures
- Source descriptor type: `gfc_array_m8` with payload type `const GFC_UINTEGER_8 *`.
- Result descriptor type: `gfc_array_i16`.
- Mask traversal uses `gfc_array_l1` plus byte strides from `GFC_DESCRIPTOR_STRIDE_BYTES`.
- Minimum seeding uses `GFC_UINTEGER_8_INFINITY` or `GFC_UINTEGER_8_HUGE`.

## Control flow
- `minloc1_16_m8` validates the chosen dimension, computes the reduction-axis stride, and constructs reduced extents/strides for output iteration.
- It allocates the destination array lazily and iterates through slices using a manual multidimensional counter.
- Each slice scan updates the winning 1-based position whenever it sees a smaller unsigned value, with `back` affecting equal-value ties.
- `mminloc1_16_m8` overlays an elementwise logical mask and only considers masked-in values; if none exist in a slice, the result remains zero.
- `sminloc1_16_m8` zero-fills the output when the scalar mask is false and otherwise delegates to the plain reducer.

## Dependencies
- `libgfortran.h` provides descriptor macros, allocation helpers, logical conversion, and runtime error support.
- `<assert.h>` is carried by the generated template.

## Integration points
- Integrates with front-end lowered Fortran `MINLOC` calls over unsigned 64-bit arrays.
- Depends on the common descriptor ABI, so it can operate on sections and temporaries as well as contiguous arrays.
- Mirrors the broader `minloc1_16_*` template family for behavior and call signatures.

## Risks
- Bugs in descriptor stride metadata would propagate directly into pointer arithmetic during slice traversal.
- Unsigned comparison semantics differ from signed and real variants, which raises the importance of correct dispatch at the call site.
- The generated nature of the file means maintenance should target the source template to avoid drift.

## Test/build signals
- Build is guarded by `HAVE_GFC_UINTEGER_8` and `HAVE_GFC_INTEGER_16`.
- Important runtime tests include strided sections, all-false masks, scalar false masks, and repeated minima under different `back` settings.
- Failure diagnostics for invalid `DIM` and funny-sized logical arrays are explicit.
