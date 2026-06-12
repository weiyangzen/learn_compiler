# Research: sources/gcc/libgfortran/generated/minloc1_16_i16.c

## Purpose
This file provides the `MINLOC` reduction-along-dimension implementation for `INTEGER(16)` source arrays, returning `INTEGER(16)` positions for each remaining slice. It exposes `minloc1_16_i16`, `mminloc1_16_i16`, and `sminloc1_16_i16`.

## Important APIs/data structures
- `gfc_array_i16` is used both for the source descriptor and the result descriptor, with the source payload read as `const GFC_INTEGER_16 *` and the destination written as `GFC_INTEGER_16 *`.
- Reduced-rank iteration state is stored in `count[]`, `extent[]`, `sstride[]`, `dstride[]`, and optional `mstride[]`.
- Sentinel setup uses `GFC_INTEGER_16_INFINITY` or `GFC_INTEGER_16_HUGE`.
- Descriptor helpers manage dimension validation, allocation, and optional bounds-checked shape enforcement.

## Control flow
- `minloc1_16_i16` converts the Fortran `DIM` argument to zero-based form, checks it against `source_rank - 1`, and computes the reduction-axis extent `len` plus element stride `delta`.
- It collapses the chosen dimension out of the output shape by copying all source dimensions except `dim` into the local `extent[]`/`sstride[]` state.
- Unallocated results are shaped and allocated dynamically; preallocated results are rank-checked and optionally extent-checked.
- The outer loop iterates over every remaining slice; the inner scan finds the minimum value along the reduction dimension and stores its 1-based position, or zero when `len <= 0`.
- `mminloc1_16_i16` adds mask handling by normalizing logical element width, searching for the first true mask entry in each slice, and then continuing the minimum scan only over masked-in elements.
- `sminloc1_16_i16` either delegates directly or fills the result with zeros when the scalar mask is false.

## Dependencies
- `libgfortran.h` for descriptor APIs, allocation, runtime error reporting, mask conversion, and export macros.
- `<assert.h>` from the generated template support set.

## Integration points
- Selected by libgfortran when compiling or lowering `MINLOC` over `INTEGER(16)` arrays with `KIND=16` results.
- Shares a code-generation template with the other `minloc1_16_*` files, differing mainly in source type and sentinel macros.
- Couples tightly to logical mask ABI via `gfc_array_l1` plus `GFOR_POINTER_TO_L1`.

## Risks
- Because source and result kinds are both 16-byte integers, type confusion bugs may be harder to notice in review than in narrower-kind instantiations.
- Manual pointer rewinding at dimension boundaries is sensitive to malformed extents or strides.
- All mask and bounds diagnostics are runtime-only; generator or caller issues can still survive compilation.
- Template changes for NaN-like first-hit behavior could affect this file even though integer NaN semantics are platform-dependent and atypical.

## Test/build signals
- Compilation is conditioned on `HAVE_GFC_INTEGER_16`.
- Useful tests include invalid `DIM`, equal-minimum ties with both `back` settings, slices with no true mask entries, and preallocated return arrays with incorrect rank or extent under bounds checking.
- The presence of dedicated masked and scalar-masked wrappers indicates distinct call paths worth separate coverage.
