# Research: sources/gcc/libgfortran/generated/minloc1_4_r16.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `REAL(16)` arrays, returning `INTEGER(4)` locations across a chosen reduction dimension. It contains unmasked, array-masked, and scalar-masked entry points.

## Important APIs/Data Structures
- Entry points: `minloc1_4_r16`, `mminloc1_4_r16`, `sminloc1_4_r16`.
- Descriptors: `gfc_array_r16` source, `gfc_array_i4` result, `gfc_array_l1` mask, and `index_type` work arrays for stride/extent state.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Floating-point state: `GFC_REAL_16 minval`, `GFC_INTEGER_4 result`, and `result2` when the masked quiet-NaN path is enabled.

## Control Flow
- `minloc1_4_r16` validates `DIM`, builds the lower-rank result shape, allocates `retarray` if it is still null, and traverses all remaining slices with a manual counter loop.
- The inner reduction compares `REAL(16)` values and uses `back` to choose whether equal minima update the result.
- `mminloc1_4_r16` coerces supported logical masks to a logical(1) byte view, restricts the scan to masked elements, and returns zero for slices with no true mask entry.
- `sminloc1_4_r16` delegates to the unmasked implementation for true or absent scalar masks and otherwise fills all result elements with zero.

## Dependencies
- Compiles only when `HAVE_GFC_REAL_16` and `HAVE_GFC_INTEGER_4` are defined.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses `GFC_REAL_16_INFINITY/HUGE` and optional `GFC_REAL_16_QUIET_NAN` feature macros.

## Integration Points
- Exported as part of libgfortran's runtime ABI for lowered `MINLOC` calls over quad-precision data.
- Follows the same generated template as other real variants, keeping masking and tie-breaking semantics aligned.
- Uses shared runtime bounds and descriptor checks for integration safety.

## Risks
- Quad-precision support is not universal, so target build configurations strongly affect whether this file is compiled.
- Floating-point NaN edge cases depend on the availability and meaning of the `QUIET_NAN` macros.
- Returned indices remain 4-byte integers even when the source values are 16-byte reals.

## Test/Build Signals
- Build signal is the feature guard plus exported entry-point symbols.
- Runtime checks cover invalid dimensions, rank mismatches, unsupported mask storage sizes, and optional extent equality checks.
- The file contains no dedicated tests.
