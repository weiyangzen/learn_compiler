# Research: sources/gcc/libgfortran/generated/minloc1_8_i2.c

## Purpose
This source provides the generated `MINLOC` runtime implementation for `INTEGER(2)` arrays reduced along a specified dimension, returning `INTEGER(8)` location values. It covers the normal, array-mask, and scalar-mask forms expected by lowered Fortran code.

## Important APIs/data structures
- Exported functions:
  - `minloc1_8_i2`
  - `mminloc1_8_i2`
  - `sminloc1_8_i2`
- Core descriptor types:
  - `gfc_array_i2` for the source array
  - `gfc_array_i8` for the result array
  - `gfc_array_l1` for logical mask arrays
- Support macros/helpers:
  - rank, extent, stride, and byte-stride descriptor accessors
  - `GFC_DIMENSION_SET`
  - `xmallocarray`
  - `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`
  - `GFOR_POINTER_TO_L1` for logical storage conversion

## Control flow
- `minloc1_8_i2` checks `DIM`, calculates the size and stride of the reduced axis, and constructs an output descriptor with rank one less than the input.
- It iterates over every retained-dimension coordinate using `count[]` and per-dimension strides, then scans the reduced axis to choose the minimum `INTEGER(2)` element.
- The output written for each slice is a 1-based index. Empty reduced lengths produce `0`.
- Tie handling depends on `back`: strict `<` for front-biased selection, `<=` for back-biased selection.
- When `GFC_INTEGER_2_QUIET_NAN` is available, the generated numeric template preserves the first comparable candidate before entering the main tie-handling loop.
- `mminloc1_8_i2` adds synchronized traversal of an array mask with byte strides. False mask entries are skipped, and slices with no selected element return `0`.
- `sminloc1_8_i2` either delegates to the plain routine or fills the result array with zeros when the scalar mask is false.

## Dependencies
- Requires `HAVE_GFC_INTEGER_2` and `HAVE_GFC_INTEGER_8`.
- Depends on libgfortran descriptor metadata and runtime allocation/error helpers.
- Optional comparison sentinels come from `GFC_INTEGER_2_INFINITY`, `GFC_INTEGER_2_HUGE`, and `GFC_INTEGER_2_QUIET_NAN`.
- Mask support is limited to the logical widths recognized by `GFOR_POINTER_TO_L1`.

## Integration points
- Serves front-end-lowered `MINLOC` calls on `INTEGER(2)` arrays with `DIM`.
- Fits into the generated `minloc1_8_*` family, so behavioral consistency across source kinds depends on the shared generator template.
- Uses shared bounds-check hooks when `compile_options.bounds_check` is enabled.

## Risks
- The descriptor-driven nested iteration is correct only if source and result descriptors are internally consistent.
- Runtime behavior around sentinel/NaN-like macros is target-configuration-sensitive.
- Scalar false masks do not short-circuit to a scalar zero; they trigger full result-shape construction followed by slice-wise zero fill.
- Unsupported logical mask element sizes abort via runtime error.

## Test/build signals
- Relevant coverage includes `MINLOC` over `INTEGER(2)` arrays with:
  - multiple ranks and non-unit strides,
  - `BACK=.true.` tie cases,
  - array masks with missing selections,
  - scalar false masks,
  - bounds-check builds for return-rank and mask-extent validation.
