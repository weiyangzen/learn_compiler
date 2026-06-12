# Research: sources/gcc/libgfortran/generated/maxloc1_8_r10.c

## Purpose
This generated source implements `MAXLOC` on `REAL(10)` arrays with `INTEGER(8)` result indices. It includes plain, array-masked, and scalar-masked entry points for dimensional reductions.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_r10`, `mmaxloc1_8_r10`, `smaxloc1_8_r10`.
- Descriptors: `gfc_array_r10` source, `gfc_array_i8` result, `gfc_array_l1` array mask.
- Descriptor/runtime helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Slice-local numeric state: `GFC_REAL_10 maxval`, `GFC_INTEGER_8 result`, and optional macro-conditioned NaN tracking.

## Control Flow
- `maxloc1_8_r10` validates `DIM`, constructs or validates the reduced-rank result descriptor, and scans each slice with the correct source stride.
- The scan seeds `maxval` from negative infinity when available, otherwise from `-HUGE`, and uses `back` to switch tie behavior. The quiet-NaN-enabled path uses an initial search for a comparable starting point before the normal pass.
- `mmaxloc1_8_r10` delegates when `mask == NULL`; otherwise it converts mask storage to logical-1 form, checks extents under bounds checking, and limits comparisons to true mask elements.
- `smaxloc1_8_r10` either forwards to the plain reducer or emits all-zero results when a false scalar mask disables the entire reduction.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Guarded by `HAVE_GFC_REAL_10` and `HAVE_GFC_INTEGER_8`.
- Depends on libgfortran descriptor APIs, allocation, bounds-checking support, logical mask conversion, and runtime diagnostics.

## Integration Points
- This is the runtime target for front-end lowered `MAXLOC` on `REAL(10)` arrays with 8-byte index results.
- The array-mask and scalar-mask entry points implement the different Fortran `MASK=` lowering cases.
- Uses the standard libgfortran convention that result descriptors have rank `source_rank - 1`.

## Risks
- Floating-point behavior is target-macro dependent because infinity and quiet-NaN support alter initialization and first-element selection.
- Extended-precision availability varies by platform, so this specialization may be absent on many builds.
- Like the other generated files, direct edits are brittle unless propagated through the generator.

## Test/Build Signals
- Exported ABI symbols are marked with `export_proto(...)`.
- Preprocessor guards clearly state the required source and result kinds for compilation.
- Runtime checks validate dimensions, result shape, logical mask size, and array/mask extent agreement, but there are no source-local tests.
