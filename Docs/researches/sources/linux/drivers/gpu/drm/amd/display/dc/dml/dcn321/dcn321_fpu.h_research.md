# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn321/dcn321_fpu.h

## Purpose
This header exposes the DCN3.21 FPU-side bandwidth bounding-box update function to the rest of the display driver.

## Important APIs/data structures
The single exported function is `dcn321_update_bw_bounding_box_fpu(struct dc *dc, struct clk_bw_params *bw_params)`. It takes the display core object and clock/bandwidth parameters and updates DML bounding-box state. The header includes `dml/display_mode_vba.h` to make DML-facing types visible to callers.

## Control flow
There is no executable logic. The header forms a narrow call boundary into `dcn321_fpu.c`; callers are responsible for invoking it in an FPU-safe context.

## Dependencies
It depends on declarations for `struct dc` and `struct clk_bw_params` from included or prior display headers and on DML VBA definitions. The include guard is named `__DCN32_FPU_H__`, which is broader than the file name and could collide with similarly named guards if introduced elsewhere.

## Integration points
DCN321 resource and clock-manager paths include this header to refresh DML/DML2 bounding boxes after clock table or platform override data is known.

## Risks
The function name explicitly ends in `_fpu`, matching the implementation's `dc_assert_fp_enabled` expectation. Calling it outside the driver's floating-point guard would violate kernel FPU usage rules.

## Test/build signals
Compilation catches prototype drift with the implementation and call sites. Runtime validation is tied to successful DCN321 bandwidth validation and mode-set behavior after bounding-box updates.
