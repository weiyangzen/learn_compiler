# Research: sources/gcc/libgfortran/generated/minloc0_16_r4.c

## Purpose
This file is the generated whole-array `MINLOC` implementation for `REAL(4)` inputs with `INTEGER(16)` result coordinates. It exports `minloc0_16_r4`, `mminloc0_16_r4`, and `sminloc0_16_r4`.

## Important APIs/Data Structures
- `gfc_array_r4` is the source descriptor and `gfc_array_i16` is the result descriptor.
- `GFC_LOGICAL_4 back` changes tie-breaking between first and last equal minima.
- `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride` carry the descriptor-walk state.
- `GFC_REAL_4_INFINITY`, `GFC_REAL_4_HUGE`, and `GFC_REAL_4_QUIET_NAN` define the initial minimum and NaN bootstrap behavior.

## Control Flow
`minloc0_16_r4` rejects rank-zero input, allocates or checks the result vector, returns zeros for any empty extent, then initializes coordinates to one and scans every element. If quiet NaN support is present, the `fast` branch searches for the first ordered candidate before switching to the normal minimum comparison loop; afterward `back` decides whether equality updates the stored coordinates. `mminloc0_16_r4` adds array-mask extent validation, converts mask storage to `LOGICAL(1)` view, initializes the destination to zero, and only evaluates selected elements. `sminloc0_16_r4` delegates on a true scalar mask and otherwise returns an all-zero coordinate vector.

## Dependencies
The implementation depends on `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Compilation requires `HAVE_GFC_REAL_4` and `HAVE_GFC_INTEGER_16`.

## Integration Points
These exported routines are the runtime targets for lowered `MINLOC` on `REAL(4)` arrays when the caller requests 16-byte result indices. They integrate through libgfortran's standard descriptor ABI and runtime allocation rules.

## Risks
NaN handling is the main semantic difference from integer variants. The masked path deliberately leaves zeros when nothing is selected, while the unmasked path defaults coordinates to one before scanning. Because the result kind is 16 bytes, portability still depends on target support beyond plain `REAL(4)`.

## Test/Build Signals
The file should only build when both kind macros are defined. Good tests include NaN-containing inputs, duplicate finite minima with both `back` modes, all-false masks, empty extents, and bounds-checked preallocated result descriptors.
