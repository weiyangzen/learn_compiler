# Research: sources/gcc/libgfortran/generated/maxloc1_8_r8.c

## Purpose
This generated runtime source implements `MAXLOC` on `REAL(8)` arrays with `INTEGER(8)` result indices. It contains the plain reducer, array-mask reducer, and scalar-mask wrapper used by libgfortran for dimensional `MAXLOC` evaluation.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_r8`, `mmaxloc1_8_r8`, `smaxloc1_8_r8`.
- Descriptor types: `gfc_array_r8` source, `gfc_array_i8` result, `gfc_array_l1` array mask.
- Descriptor helpers and runtime services: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Slice-local values: `GFC_REAL_8 maxval`, `GFC_INTEGER_8 result`, and the shared count/extent/stride arrays.

## Control Flow
- `maxloc1_8_r8` converts the caller’s `DIM` to zero-based indexing, derives the reduced shape, allocates or validates the destination descriptor, and scans each non-reduced slice.
- Within a slice it keeps track of the current maximum `REAL(8)` value and the 1-based winning index. `back` determines first-match versus last-match tie behavior, while macro-conditioned NaN handling can alter how the initial comparable element is established.
- `mmaxloc1_8_r8` handles `mask == NULL` by delegation, otherwise converts the mask to logical-1 storage, validates extents in bounds-checking builds, and ignores masked-out elements during comparison.
- `smaxloc1_8_r8` is the scalar-mask specialization: true or absent masks delegate to `maxloc1_8_r8`, and false masks produce a correctly shaped all-zero result without scanning the source.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Built only when `HAVE_GFC_REAL_8` and `HAVE_GFC_INTEGER_8` are defined.
- Depends on the libgfortran descriptor ABI, allocation helper, mask adaptation helper, and runtime diagnostics.

## Integration Points
- This is the runtime implementation selected for `MAXLOC` on `REAL(8)` arrays with 8-byte location results.
- The three entry points correspond to the unmasked, array-mask, and scalar-mask Fortran intrinsic forms.
- The destination descriptor contract is shared with the rest of libgfortran: rank is input rank minus one and indices are 1-based.

## Risks
- Behavior for NaN-heavy input is target-macro dependent, which can complicate cross-platform debugging.
- Return value zero is overloaded as the “no valid location” result for empty or fully masked-out slices, so callers must interpret it correctly.
- Because the file is generated, fixes made only here are likely to drift from neighboring specializations.

## Test/Build Signals
- `export_proto(...)` makes the runtime ABI surface explicit.
- Compile-time guards show this specialization only participates when `REAL(8)` and `INTEGER(8)` support are available.
- Runtime checks validate dimensions, result rank/extents, mask size, and mask/source extent equality, but there is no file-local test harness.
