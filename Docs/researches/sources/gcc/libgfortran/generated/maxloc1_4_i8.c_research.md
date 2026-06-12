# Research: sources/gcc/libgfortran/generated/maxloc1_4_i8.c

## Purpose
This generated file implements the `INTEGER(8) -> INTEGER(4)` `MAXLOC` specialization. It scans `gfc_array_i8` source arrays along a selected dimension and returns the one-based position of the maximum element in a rank-reduced `gfc_array_i4`.

## Important APIs/data structures
- `maxloc1_4_i8(...)` performs the unmasked reduction.
- `mmaxloc1_4_i8(...)` adds logical array mask support.
- `smaxloc1_4_i8(...)` handles scalar logical masks.
- `gfc_array_i8` carries source storage and shape metadata; `gfc_array_i4` holds the resulting locations.
- Local arrays `count`, `extent`, `sstride`, `dstride`, and `mstride` encode the manual multidimensional walk.

## Control flow
The plain reducer validates and zero-bases `DIM`, collects per-dimension extents and strides excluding the reduced axis, allocates the destination descriptor when needed, and scans each source slice. It initializes `maxval` from `-GFC_INTEGER_8_INFINITY` or `(-GFC_INTEGER_8_HUGE - 1)`, records a one-based `result`, and uses `BACK` to decide whether ties update the stored location. If the reduced extent is empty, it stores zero. The masked reducer first handles the `mask == NULL` shortcut, then normalizes arbitrary logical mask kinds to a `GFC_LOGICAL_1` view, checks shape equality when enabled, and performs the same scan restricted to true mask entries. The scalar-mask wrapper creates an all-zero result without reading the source when the scalar mask is false.

## Dependencies
The file depends on `libgfortran.h` and `assert.h`, and is compiled only when `HAVE_GFC_INTEGER_8` and `HAVE_GFC_INTEGER_4` are defined. Supporting runtime hooks include `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`. The shared generator also leaves `GFC_INTEGER_8_QUIET_NAN` conditional code in place.

## Integration points
The exported symbols are `maxloc1_4_i8`, `mmaxloc1_4_i8`, and `smaxloc1_4_i8`. They are selected by the frontend for `MAXLOC` calls over eight-byte integer arrays whose location result kind is four bytes.

## Risks
The location result kind is narrower than the source element kind, so a wrong frontend/runtime pairing would be easy to miss at the C level. The explicit carry logic that advances `count[]` across dimensions is repetitive and sensitive to any generator bug. Array-mask behavior depends on correct mask byte strides for possibly noncontiguous masks.

## Test/build signals
Compilation is fully conditional on kind availability and there is no standalone runner here. Strong regression tests would cover very large negative and positive integers, equal maxima with `BACK`, masked scans with sparse true entries, false scalar masks, and reuse of caller-supplied result descriptors.
