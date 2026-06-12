# Research: sources/gcc/libgfortran/generated/maxloc1_16_m4.c

## Purpose
Implements the dimension-reducing libgfortran `MAXLOC` specialization for unsigned integer(kind=4) input with 16-byte result indices. It returns maximal positions along the requested dimension for each remaining slice and supports array masks, scalar masks, and `BACK`.

## Important APIs/Data Structures
- Entry points: `maxloc1_16_m4`, `mmaxloc1_16_m4`, `smaxloc1_16_m4`.
- `gfc_array_i16` is the output descriptor, `gfc_array_m4` is the source descriptor, and `gfc_array_l1` is the mask descriptor.
- Core helpers include `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `runtime_error`.

## Control Flow
The routine translates `pdim` to zero-based indexing, validates it, and records `len` and `delta` for the reduced dimension. It then constructs stride/extent tables for all retained dimensions, allocates or validates the reduced-rank return descriptor, and exits if any output extent is zero. For each slice, it scans linearly along the reduced dimension with an unsigned sentinel and updates the 1-based result when a better value appears; `back` enables last-equal wins. The masked variant performs the same scan while advancing a normalized logical mask and produces `0` when nothing in the slice is selected. The scalar-mask wrapper either delegates or writes zeros across the whole result.

## Dependencies
Depends on `libgfortran.h` and `assert.h`. It is compiled when `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_16` are available; optional branches depend on `GFC_UINTEGER_4_INFINITY`, `GFC_UINTEGER_4_QUIET_NAN`, and `HAVE_GFC_LOGICAL_16`.

## Integration Points
Serves compiler-lowered `MAXLOC` reductions on unsigned 4-byte arrays with kind-16 results. It integrates with the shared libgfortran reduced-rank descriptor rules and logical-mask normalization.

## Risks
Unsigned comparisons depend on correct first-value seeding when no true negative sentinel exists. The manual descriptor walk is prone to stride rollover mistakes on sliced arrays. Because the source is generated, cross-variant consistency is a maintenance concern.

## Test/Build Signals
No local tests are present. Good signals are gated compilation, runtime tests for `BACK` ties and no-selected-element masks, and bounds-check builds that cover descriptor and extent validation branches.
