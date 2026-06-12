# Research: sources/gcc/libgfortran/generated/findloc1_s4.c

## Purpose
Provides the rank-reducing `FINDLOC` implementation for `CHARACTER(KIND=4)` arrays. It searches fixed-width 4-byte character elements along one dimension and returns reduced-rank index results.

## Important APIs/Data Structures
- `findloc1_s4`, `mfindloc1_s4`, `sfindloc1_s4`.
- `gfc_array_s4` source descriptor and `gfc_array_index_type` destination descriptor.
- `len_array` and `len_value` element-length parameters.
- `compare_string_char4` for `CHARACTER(KIND=4)` element comparison, plus shared descriptor helpers from `libgfortran.h`.

## Control Flow
The control structure mirrors `findloc1_s1`: validate the dimension, compute source length and stride for the searched axis, derive extents/strides for the remaining axes, allocate or validate the destination descriptor, and walk every reduced-rank slice. Source pointer movement is scaled by `len_array`, and each candidate string is checked with `compare_string_char4(len_array, src, len_value, value)`. The stored answer is the first matching 1-based position in the chosen direction, or `0`.

The masked path overlays logical-array masking with byte strides and normalized `GFC_LOGICAL_1` access. The scalar-mask path either delegates to the unmasked function or performs result shaping plus zero-fill when the scalar mask is false.

## Dependencies
Requires `libgfortran.h`, `<assert.h>`, `HAVE_GFC_UINTEGER_4`, and the string helper `compare_string_char4`. It also depends on the generic mask-pointer normalization service.

## Integration Points
This file is the character-kind-4 member of the libgfortran `FINDLOC` family and is reached from lowered Fortran code operating on wide-character arrays. It shares the same descriptor ABI and result-shaping behavior as the numeric and kind-1 character variants.

## Risks
As with `findloc1_s1`, incorrect string length metadata would invalidate all pointer arithmetic. Wide-character comparison semantics are delegated to `compare_string_char4`, so any normalization or padding rules live outside this file. Generated duplication across kind variants can hide family-wide bugs.

## Test/Build Signals
Compilation is gated by `#if defined (HAVE_GFC_UINTEGER_4)`. The file exports three runtime entry points and contains the same result-shape validation hooks used throughout the `findloc1_*` family.
