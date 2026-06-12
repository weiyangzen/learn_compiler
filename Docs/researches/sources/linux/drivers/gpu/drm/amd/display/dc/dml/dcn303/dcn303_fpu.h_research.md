# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn303/dcn303_fpu.h

## Purpose
This header declares the DCN 3.03 FPU helper entry points for bandwidth bounding-box updates and SoC latency initialization.

## Important APIs/Data Structures
- `dcn303_fpu_update_bw_bounding_box(struct dc *dc, struct clk_bw_params *bw_params)` rebuilds DCN 3.03 DML clock limits.
- `dcn303_fpu_init_soc_bounding_box(struct bp_soc_bb_info bb_info)` imports BIOS latency values into the DCN 3.03 SoC table.

## Control Flow
The header contains no executable logic. It supplies the external callable surface implemented by `dcn303_fpu.c`.

## Dependencies
- Relies on prior declarations of `struct dc`, `struct clk_bw_params`, and `struct bp_soc_bb_info` from the display driver include graph.
- The implementation requires FPU-safe calling context and validates it with `dc_assert_fp_enabled()`.

## Integration Points
- Included by DCN 3.03 resource code that owns DML setup and clock-table updates.
- Keeps DCN 3.03 public FPU surface intentionally narrow: only bounding-box initialization and update are exposed.

## Risks
- Type dependencies are not included directly, so changes to caller include order can break compilation.
- The header does not document the FPU precondition directly.
- Any future DCN 3.03-specific watermark/DLG helper would require extending this contract.

## Test/Build Signals
- Compile and link validation should ensure both prototypes match the implementation.
- Runtime integration should exercise update after clock-manager initialization and init after BIOS bounding-box discovery.
