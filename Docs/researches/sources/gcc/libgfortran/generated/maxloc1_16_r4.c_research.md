# Research: sources/gcc/libgfortran/generated/maxloc1_16_r4.c

## Purpose
This generated libgfortran runtime unit implements the `MAXLOC` intrinsic for `gfc_array_r4` inputs and `gfc_array_i16` results when the caller reduces along a `DIM=` argument. It covers the plain reduction, logical array mask, and scalar logical mask cases for the `REAL(4) -> INTEGER(16)` specialization, including `BACK=` tie handling.

## Important APIs/data structures
- `maxloc1_16_r4(...)` performs the unmasked reduction.
- `mmaxloc1_16_r4(...)` performs the same reduction with a logical array mask.
- `smaxloc1_16_r4(...)` handles a scalar logical mask and emits all-zero results when the scalar mask is false.
- `gfc_array_r4` and `gfc_array_i16` descriptors carry rank, extents, strides, and base addresses.
- Local arrays `count`, `extent`, `sstride`, `dstride`, and `mstride` implement explicit multidimensional iteration outside the reduced dimension.

## Control flow
`maxloc1_16_r4` converts the Fortran `DIM` argument to zero-based indexing, validates it against the source rank, derives the reduced-axis extent/stride, and builds a rank-minus-one result descriptor if `retarray` is not already allocated. It then iterates every outer slice, scans the reduced dimension, seeds the running maximum from `-GFC_REAL_4_INFINITY` or `-GFC_REAL_4_HUGE`, and writes the one-based location of the best value or `0` for empty reductions. The comparison is `>=` when `back` is true and `>` otherwise. The masked variant either delegates to the plain path when `mask == NULL` or normalizes the mask to `GFC_LOGICAL_1`, searches for the first masked-in element, and then continues the reduction only across true mask entries. The scalar-mask variant delegates when the scalar mask is absent or true; otherwise it allocates or validates the result descriptor and fills every output element with zero.

## Dependencies
The file depends on `libgfortran.h` and `assert.h`. It is compiled only when `HAVE_GFC_REAL_4` and `HAVE_GFC_INTEGER_16` are both defined. Runtime helpers used here include `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`. The floating-point reduction also contains `GFC_REAL_4_QUIET_NAN` branches so NaN-containing scans preserve the template's expected first-hit behavior.

## Integration points
The libgfortran ABI exports `maxloc1_16_r4`, `mmaxloc1_16_r4`, and `smaxloc1_16_r4` through `export_proto(...)`. GCC's Fortran frontend can lower `MAXLOC` directly to these symbols when the array element kind is `REAL(4)` and the result kind is `INTEGER(16)`, with descriptor layout and mask semantics matching the rest of the runtime.

## Risks
This is generated code, so any template bug propagates to many sibling files. The rank-minus-one result convention makes low-rank edge cases sensitive to descriptor correctness. The masked path depends on correct byte strides and mask-kind normalization. `BACK=` changes only tie resolution, so regressions are easy to miss unless equal-maximum cases are tested explicitly. With bounds checking disabled, malformed caller descriptors are not defended aggressively.

## Test/build signals
Build participation is gated entirely by the preprocessor kind checks and successful symbol export. There is no file-local test harness. Useful regression coverage for this specialization would exercise empty extents, NaN-containing slices, equal maxima with both `BACK` settings, masked-out slices returning zero, and preallocated result descriptors with and without bounds checking.
