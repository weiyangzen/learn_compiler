# Research: sources/gcc/libgfortran/generated/minloc1_4_r8.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `REAL(8)` arrays, returning `INTEGER(4)` indices for the reduced dimension. It exposes unmasked, array-masked, and scalar-masked entry points.

## Important APIs/Data Structures
- Entry points: `minloc1_4_r8`, `mminloc1_4_r8`, `sminloc1_4_r8`.
- Descriptors: `gfc_array_r8` source, `gfc_array_i4` result, `gfc_array_l1` mask, and `index_type` arrays for traversal state.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Floating-point state: `GFC_REAL_8 minval`, `GFC_INTEGER_4 result`, and `result2` for masked quiet-NaN fallback.

## Control Flow
- `minloc1_4_r8` validates `DIM`, computes the result shape by skipping the reduced axis, allocates `retarray` on first use, and traverses all remaining slices with `count[]`, `sstride[]`, and `dstride[]`.
- The inner loop compares each `REAL(8)` candidate and uses the `back` argument to decide whether later equal minima should replace earlier ones.
- `mminloc1_4_r8` remaps supported logical masks to logical(1), only considers true-mask elements, and writes zero when a slice has no selected elements.
- `sminloc1_4_r8` forwards to the unmasked routine for true or absent scalar masks and otherwise fills the result array with zeros.

## Dependencies
- Compiles only when `HAVE_GFC_REAL_8` and `HAVE_GFC_INTEGER_4` are defined.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses `GFC_REAL_8_INFINITY/HUGE` and optional `GFC_REAL_8_QUIET_NAN` macros.

## Integration Points
- Exported for libgfortran's lowered `MINLOC` implementation over double-precision arrays.
- Shares the same generated template as the other real and integer variants, so control flow stays uniform across kinds.
- Optional bounds checking ties it into global runtime diagnostics.

## Risks
- NaN-related behavior remains target- and macro-dependent.
- Returned indices are only 4-byte integers even when source arrays may be very large.
- As generated code, local edits are brittle and should normally be made in the upstream template.

## Test/Build Signals
- Build success is controlled by the feature guard and symbol export.
- Runtime safety checks cover bad dimensions, result-rank mismatches, unsupported logical mask sizes, and optional equal-extent validation.
- No direct tests appear in the file.
