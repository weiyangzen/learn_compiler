# Research: sources/gcc/libgfortran/generated/minloc1_4_m1.c

## Purpose
Generated libgfortran implementation of `MINLOC` for unsigned integer `MOLD`-style arrays stored as `gfc_array_m1`, returning `INTEGER(4)` locations. It handles unmasked, array-masked, and scalar-masked calls.

## Important APIs/Data Structures
- Entry points: `minloc1_4_m1`, `mminloc1_4_m1`, `sminloc1_4_m1`.
- Descriptors: `gfc_array_m1` source, `gfc_array_i4` result, `gfc_array_l1` mask, and `index_type` arrays for extents and strides.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Numeric state: `GFC_UINTEGER_1 minval`, `GFC_INTEGER_4 result`, and `result2` when `GFC_UINTEGER_1_QUIET_NAN` is available.

## Control Flow
- `minloc1_4_m1` validates `DIM`, projects the result descriptor by dropping the reduction axis, allocates `retarray` if needed, and iterates remaining slices with a manual multidimensional counter.
- The slice scan uses descriptor strides to walk `GFC_UINTEGER_1` elements and updates the 1-based answer using `<` or `<=` depending on `back`.
- `mminloc1_4_m1` converts supported logical masks to a logical(1) view, only evaluates masked-in elements, and returns zero when a slice has no true mask values.
- `sminloc1_4_m1` delegates to the unmasked implementation when the scalar mask is absent or true, and otherwise fills the result array with zero.

## Dependencies
- Compiles only when `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_4` are defined.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses `GFC_UINTEGER_1_INFINITY/HUGE` and optional `GFC_UINTEGER_1_QUIET_NAN` feature macros.

## Integration Points
- Exported for libgfortran's ABI-level support of unsigned-integer `MINLOC` lowering.
- Shares its generated algorithm with the signed integer and real variants, differing mainly in source descriptor and comparison type.
- Respects global runtime bounds checking hooks.

## Risks
- Unsigned element ordering is straightforward, but the template still contains quiet-NaN-style fallback code controlled by target macros.
- Template-generated duplication means semantic fixes must be propagated across the sibling `m*` files.
- Zero remains the sentinel for masked-out slices, so integration code must not reinterpret it as a valid location.

## Test/Build Signals
- Build signal is the feature guard and successful export of `minloc1_4_m1`, `mminloc1_4_m1`, and `sminloc1_4_m1`.
- Runtime diagnostics catch invalid `DIM`, result-rank mismatches, unsupported logical mask sizes, and optional mask extent mismatches.
- The file contains no local tests.
