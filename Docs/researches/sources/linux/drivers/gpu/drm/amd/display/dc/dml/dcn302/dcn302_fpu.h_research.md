# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn302/dcn302_fpu.h

## Purpose
This header declares the DCN 3.02 FPU helper entry points for initializing SoC latency parameters and updating the DML bandwidth bounding box.

## Important APIs/Data Structures
- `dcn302_fpu_init_soc_bounding_box(struct bp_soc_bb_info bb_info)` imports BIOS latency values.
- `dcn302_fpu_update_bw_bounding_box(struct dc *dc, struct clk_bw_params *bw_params)` updates DML IP/SoC clock limits from runtime clock-manager and BIOS information.

## Control Flow
There is no runtime control flow in the header. It provides the declarations consumed by resource-management code that coordinates FPU entry and calls the implementation.

## Dependencies
- Relies on caller include context for `struct bp_soc_bb_info`, `struct dc`, and `struct clk_bw_params`.
- Implemented by `dcn302_fpu.c`, which depends on DCN 2.0 FPU helpers and DCN 3.02 resource definitions.

## Integration Points
- Exposes the only DCN 3.02-specific FPU hooks in this file group.
- Intended to be included by DCN 3.02 resource code that owns DML initialization and update sequencing.

## Risks
- The header does not express the required `dc_assert_fp_enabled()` precondition; callers must know they are entering FPU-only code.
- Missing direct includes for referenced types make compile success sensitive to transitive include order.
- The API surface is narrow, so any DCN 3.02 watermark or DLG customization must be routed elsewhere or added deliberately.

## Test/Build Signals
- Compile and link coverage should verify that both prototypes match `dcn302_fpu.c`.
- Integration tests should call the update path after clock-manager initialization and confirm that `dc->dml` is reinitialized with DCN 3.02-specific tables.
