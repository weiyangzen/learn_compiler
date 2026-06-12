# Research: sources/gcc/libgfortran/generated/maxloc1_4_m16.c

## Purpose
This translation unit is the `gfc_array_m16` / `GFC_UINTEGER_16` specialization of generated `MAXLOC`, producing `gfc_array_i4` locations. It supports dimensional reduction with `BACK`, logical array masks, and scalar masks for the widest unsigned integer storage kind present in this subset.

## Important APIs/data structures
- `maxloc1_4_m16(...)` is the plain reducer.
- `mmaxloc1_4_m16(...)` reduces over true mask elements only.
- `smaxloc1_4_m16(...)` handles scalar logical masks.
- `gfc_array_m16` holds unsigned source values; `gfc_array_i4` holds one-based result locations.
- Manual traversal state lives in `count`, `extent`, `sstride`, `dstride`, and `mstride`.

## Control flow
The unmasked path validates the requested dimension, derives slice length and stride, and either allocates or validates the rank-reduced destination descriptor. It initializes `maxval` from `-GFC_UINTEGER_16_INFINITY` when available or zero otherwise, scans the reduced dimension, and updates the stored location according to `BACK` tie semantics. Empty reductions yield zero. The masked path reuses the unmasked implementation when no mask descriptor is provided; otherwise it rewrites the mask pointer to a `GFC_LOGICAL_1` view, verifies extents under bounds checking, then scans only masked-in elements. The scalar-mask path delegates when the scalar is null or true and otherwise writes zeros to the full result array.

## Dependencies
The file includes `libgfortran.h` and `assert.h` and is compiled only when `HAVE_GFC_UINTEGER_16` and `HAVE_GFC_INTEGER_4` are defined. It uses `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`. Shared template remnants include conditional `GFC_UINTEGER_16_QUIET_NAN` code.

## Integration points
The exported symbols are `maxloc1_4_m16`, `mmaxloc1_4_m16`, and `smaxloc1_4_m16`. They are part of libgfortran's exact-kind dispatch surface for frontend-lowered `MAXLOC` calls.

## Risks
The widest unsigned kind is often less common in test matrices, so latent generator bugs may survive longer here. Initialization to zero is correct for unsigned values but would be wrong for signed templates, making template parameter mix-ups particularly dangerous. As elsewhere, the mask and result-descriptor branches duplicate shape logic that must stay synchronized.

## Test/build signals
This file only participates in builds that support both the 16-byte unsigned kind and four-byte integer results. It has no standalone tests. Regression signals should include large unsigned values, ties with both `BACK` modes, sparse and all-false masks, empty reductions, and caller-supplied output descriptors.
