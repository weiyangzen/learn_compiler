# Research: sources/gcc/libgfortran/generated/maxloc1_16_r8.c

## Purpose
This file is the `REAL(8) -> INTEGER(16)` specialization of libgfortran's generated `MAXLOC` implementation. It computes rank-reducing locations for `gfc_array_r8` inputs, supports `BACK=`, and provides both array-mask and scalar-mask entry points.

## Important APIs/data structures
- `maxloc1_16_r8(...)` is the plain `MAXLOC` reducer.
- `mmaxloc1_16_r8(...)` adds logical array mask handling.
- `smaxloc1_16_r8(...)` handles a scalar logical mask.
- `gfc_array_r8` and `gfc_array_i16` descriptors expose extents, strides, rank, and storage pointers through `GFC_DESCRIPTOR_*` macros.
- Slice traversal uses local `count`, `extent`, `sstride`, `dstride`, and masked-path `mstride` arrays.

## Control flow
The unmasked entry validates `DIM`, computes the reduced-axis length and stride, rewrites the output descriptor as rank minus one if needed, and scans each outer slice independently. For each slice it initializes `maxval` from `-GFC_REAL_8_INFINITY` or `-GFC_REAL_8_HUGE`, tracks a one-based `result`, and applies `back ? >= : >` to resolve ties. Empty reduced extents produce `0`. The masked entry first short-circuits to `maxloc1_16_r8` when `mask == NULL`; otherwise it validates mask storage size, converts the mask base pointer to logical-kind-1 view, enforces shape equality under bounds checking, and reduces only over true mask elements. The scalar-mask path is a thin wrapper: true or null scalar masks delegate to the plain reducer, and false scalar masks materialize an all-zero result array without inspecting the source values.

## Dependencies
The file includes `libgfortran.h` and `assert.h`, and is compiled only when `HAVE_GFC_REAL_8` and `HAVE_GFC_INTEGER_16` are available. It uses `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and global `compile_options.bounds_check`. `GFC_REAL_8_QUIET_NAN` branches specialize the scan so NaNs do not accidentally bypass the template's maximum-selection rules.

## Integration points
`export_proto(...)` publishes `maxloc1_16_r8`, `mmaxloc1_16_r8`, and `smaxloc1_16_r8` as runtime symbols. They are selected by the Fortran frontend when lowering `MAXLOC` over `REAL(8)` arrays that require an `INTEGER(16)` location result.

## Risks
The descriptor walk is hand-unrolled and generated, so off-by-one errors would affect every slice. Tie-breaking behavior depends entirely on the `back` branch and is easy to regress if the template changes. Mask handling is fragile around nondefault logical kinds because it relies on pointer reinterpretation plus byte strides. NaN behavior is template-driven and must remain aligned with other `MAXLOC` real variants.

## Test/build signals
This translation unit has no standalone executable path; build success means the kind guard passed and the file compiled into libgfortran. Regression value comes from runtime tests that cover equal maxima, NaN presence, masked scans, false scalar masks, zero-length reductions, and reuse of caller-allocated `gfc_array_i16` results.
