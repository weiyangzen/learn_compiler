# Research: sources/gcc/libgfortran/generated/findloc1_c17.c

## Purpose
This generated file implements the `DIM=` form of `FINDLOC` for `GFC_COMPLEX_17` arrays. Instead of returning a full coordinate vector, it reduces one dimension and writes the first or last matching index along that dimension into a result array of rank `source_rank - 1`.

## Important APIs/Data Structures
- Exported symbols are `findloc1_c17`, `mfindloc1_c17`, and `sfindloc1_c17`.
- Inputs use `gfc_array_c17`; outputs use `gfc_array_index_type`.
- The reduced dimension is passed indirectly via `const index_type *pdim`; masked search again uses `gfc_array_l1` plus `GFOR_POINTER_TO_L1`.
- Descriptor helpers include `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, and `bounds_ifunction_return`.

## Control Flow
- Convert `pdim` from Fortran 1-based indexing to a zero-based `dim`, reject out-of-range values with `runtime_error`, and split source extents/strides into the kept dimensions around that removed axis.
- Allocate the result descriptor when absent, computing its shape from all dimensions except `dim`; otherwise verify its rank and bounds when checking is enabled.
- For each outer slice, scan linearly along the removed dimension using `delta`, storing the first or last matching position in `*dest`, or zero if no match occurs.
- `mfindloc1_c17` adds parallel mask traversal via `mdelta`, and `sfindloc1_c17` either delegates to the unmasked routine or quickly writes zeros to every result element when the scalar mask is false.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Compiles only under `#if defined (HAVE_GFC_COMPLEX_17)`.
- Depends on libgfortran runtime error, allocation, bounds-check, and logical-conversion helpers.

## Integration Points
- Reached from compiler-lowered `FINDLOC(array, value, dim=...)` calls over complex-17 arrays.
- Produces the reduced-rank result shape expected by the Fortran front end rather than a coordinate vector.
- Masked entry points provide both array-mask and scalar-mask lowering targets.

## Risks
- Matching uses exact complex equality, so NaN-containing values never match and no tolerance exists.
- The code has to remap strides/extents around the removed dimension manually; off-by-one generator bugs here would corrupt all `DIM=` results.
- Scalar false-mask handling still allocates and shapes the result array, so descriptor correctness remains mandatory even on the trivial path.

## Test/Build Signals
- `export_proto(...)` marks the three ABI entry points.
- `bounds_ifunction_return` validates the reduced-rank result shape when runtime bounds checking is active.
- Build viability depends on targets defining `HAVE_GFC_COMPLEX_17`; no file-local tests exist.
