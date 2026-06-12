# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_transform_v.h

## Purpose
This header declares the DCE11 underlay/video transform constructor and the underlay OPP color-management functions that are installed into the transform vtable.

## Important APIs and Data Structures
- Defines `LB_TOTAL_NUMBER_OF_ENTRIES` as 1712 and `LB_BITS_PER_ENTRY` as 144.
- Declares `dce110_transform_v_construct()`.
- Declares underlay CSC and regamma functions: default CSC, CSC adjustment, PWL regamma programming, regamma LUT power, and regamma mode setting.
- Includes `../dce/dce_transform.h` for `struct dce_transform`, `struct transform`, and transform callback types.

## Control Flow
The header itself has no runtime flow. It coordinates separately compiled implementation files: scaler/line-buffer logic in `dce110_transform_v.c`, CSC in `dce110_opp_csc_v.c`, and regamma in `dce110_opp_regamma_v.c`.

## Dependencies
- Depends on DCE transform definitions and color/gamma parameter structures from AMD DC.
- Implementations depend on DCE11 underlay register definitions.

## Integration Points
- Included by all underlay transform and color-management implementation files in this group.
- Used by resource code to construct a `struct dce_transform` for the underlay pipe.

## Risks
- The header groups transform, CSC, and regamma declarations together; build rules must include all corresponding objects to satisfy symbols.
- `dce110_opp_set_regamma_mode_v()` is declared even though its implementation is currently a stub.

## Test and Build Signals
- Build signal is successful linkage of transform, CSC, and regamma objects.
- Runtime validation is successful construction and use of scaler plus color-management callbacks.
- No tests were run for this research pass.
