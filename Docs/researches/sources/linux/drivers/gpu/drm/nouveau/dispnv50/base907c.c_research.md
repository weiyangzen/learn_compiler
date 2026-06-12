# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/base907c.c

## Purpose
This file implements 907c-class base-channel support, adding input LUT and CSC programming on top of the primary surface programming inherited from earlier generations.

## Important APIs/Data Structures
- `base907c_image_set()` emits NV907C present and surface methods.
- `base907c_xlut_set()` and `base907c_xlut_clr()` manage base/output LUT context and enable modes.
- `base907c_ilut()` prepares input LUT mode and load function based on LUT size.
- `base907c_csc()` converts DRM CTM values into 19-bit S3.16 hardware coefficients; `base907c_csc_set()` and `base907c_csc_clr()` emit CSC methods.
- `base907c` is exported for reuse by `base917c.c`.

## Control Flow
Atomic preparation can request an input LUT or CSC matrix. The base function table converts those requests into `nv50_wndw_atom.xlut` and `csc` fields, then commit emits LUT context, CSC ownership/coefficient methods, image methods, and update. Construction delegates to `base507c_new_()` with adjusted interlock bit spacing.

## Dependencies
The file depends on NV907C method definitions, NVIF push helpers, DRM CTM representation, `head907d_olut_load`, and common base helpers from `base507c.c`.

## Integration Points
`nv50_base_new()` selects it for GF110 class base channels. `base917c.c` reuses the exported `base907c` function table while changing the DRM format list.

## Risks
CSC conversion clamps values with integer/fraction extraction from signed DRM fixed-point values; subtle sign or saturation errors change color output. LUT programming depends on matching handle, offset, and mode values prepared elsewhere. Surface programming no longer includes the 507c FP16 processing branch, so format handling differs by class.

## Test/Build Signals
Runtime signals include working primary scanout, successful input LUT and CTM color tests, correct rejection or handling of 257 versus 1024 LUT sizes, and no LUT context leaks after clear. Build signals include availability of NV907C method macros and `head907d_olut_load`.
