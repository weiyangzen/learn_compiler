# Research: sources/gcc/libgfortran/generated/maxloc0_16_i8.c

## Purpose
This generated source implements `MAXLOC` for `INTEGER(8)` arrays with `INTEGER(16)` result indices. It is the signed 64-bit specialization of the standard unmasked, masked, and scalar-mask `MAXLOC` routines.

## Important APIs/Data Structures
- `maxloc0_16_i8`, `mmaxloc0_16_i8`, `smaxloc0_16_i8`.
- `gfc_array_i8` source descriptors, `gfc_array_i16` result descriptors, and `gfc_array_l1` mask descriptors.
- Traversal metadata arrays `count`, `extent`, `sstride`, and `mstride`.
- Logical-mask conversion via `GFOR_POINTER_TO_L1`.

## Control Flow
- Validates source rank and creates a rank-sized result vector if needed.
- Precomputes source extents and strides; if any dimension is empty, writes zeros and exits.
- The unmasked function initializes the result to ones, sets `maxval` to the minimum `INTEGER(8)` sentinel, and walks the array in descriptor order.
- On each element, it updates both `maxval` and the returned coordinate vector when the comparison succeeds; equality is included only when `back` requests the last matching location.
- The masked function delegates when `mask` is null, otherwise checks array/mask conformance and advances source and mask pointers together.
- The scalar-mask wrapper maps false to an all-zero result and otherwise reuses the main implementation.

## Dependencies
- `libgfortran.h`, `<assert.h>`, descriptor bounds helpers, `runtime_error`, and `xmallocarray`.

## Integration Points
- Supports compiler-generated `MAXLOC` lowering for 64-bit signed integer arrays.
- Participates in the generated `maxloc0_16_*` family that shares identical control flow across numeric kinds.

## Risks
- Because iteration is driven by descriptor strides, unusual noncontiguous slices rely on metadata correctness rather than specialized fast paths.
- Runtime bounds checking is optional, so some mismatches are unchecked in production builds.
- Logical mask kinds outside the supported widths result in an immediate runtime error.
- The duplicated template family increases the risk of inconsistent manual edits.

## Test/Build Signals
- Build guards: `HAVE_GFC_INTEGER_8` and `HAVE_GFC_INTEGER_16`.
- No file-local tests are present; validation is indirect through libgfortran `MAXLOC` intrinsic regression coverage and platform builds with 64-bit integer support.
