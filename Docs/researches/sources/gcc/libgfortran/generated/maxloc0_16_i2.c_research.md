# Research: sources/gcc/libgfortran/generated/maxloc0_16_i2.c

## Purpose
This generated runtime unit implements `MAXLOC` for `INTEGER(2)` arrays, returning a rank-length `INTEGER(16)` vector of 1-based positions. It includes the plain, masked, and scalar-mask entry points required by the Fortran intrinsic surface.

## Important APIs/Data Structures
- `maxloc0_16_i2`, `mmaxloc0_16_i2`, `smaxloc0_16_i2`.
- `gfc_array_i2` source descriptors and `gfc_array_i16` result descriptors.
- `gfc_array_l1` mask descriptors after normalization with `GFOR_POINTER_TO_L1`.
- Standard libgfortran descriptor and bounds-check helpers.

## Control Flow
- Rejects rank-0 input, allocates the return vector if absent, and conditionally validates result/mask shapes.
- Materializes stride and extent arrays used to traverse arbitrary-rank descriptors.
- For empty extents, returns zeros immediately as the Fortran no-location result.
- Unmasked scanning starts with the smallest signed 2-byte sentinel and updates the stored coordinate vector when the current element beats the previous maximum, using `>=` for `back=.true.` tie resolution.
- Masked scanning first handles `mask == NULL` by delegation, then walks data and mask in lockstep so only selected elements can establish or replace the current maximum.
- Scalar-mask scanning is a cheap wrapper that either delegates or fills zeros.

## Dependencies
- `libgfortran.h`, `<assert.h>`, allocation helpers, runtime error helpers, and logical-mask conversion support.

## Integration Points
- Reached from compiler-generated `MAXLOC` calls for `INTEGER(2)` sources with a 16-byte result kind.
- Shares the numeric template used by the other signed-integer and real specializations.

## Risks
- Behavior depends on descriptor stride correctness because traversal is entirely metadata-driven.
- Result and mask bounds are only validated when bounds checking is enabled.
- Generated duplication makes local divergence risky if only one specialization is changed.
- Unexpected logical mask storage sizes trigger a runtime failure.

## Test/Build Signals
- Gated by `HAVE_GFC_INTEGER_2` and `HAVE_GFC_INTEGER_16`.
- The file has no embedded unit tests; confidence depends on libgfortran `MAXLOC` regression coverage for masks, empty arrays, and `back` semantics.
