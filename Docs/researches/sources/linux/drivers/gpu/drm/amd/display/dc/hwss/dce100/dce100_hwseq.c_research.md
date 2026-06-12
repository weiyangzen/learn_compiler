# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce100/dce100_hwseq.c

## Purpose
This source implements DCE 10.0 hardware sequencer specialization. It adds display power-gating control through BIOS command tables, bandwidth prepare/optimize hooks, constructor overrides, and a DCE surface DCC/tiling reset helper.

## Important APIs/Data Structures
The file defines `struct dce100_hw_seq_reg_offsets` and a static `reg_offsets` table for CRTC register offsets. Public functions are `dce100_enable_display_power_gating`, `dce100_prepare_bandwidth`, `dce100_optimize_bandwidth`, `dce100_hw_sequencer_construct`, and `dce100_reset_surface_dcc_and_tiling`.

## Control Flow
Power gating maps `PIPE_GATING_CONTROL_INIT`, `ENABLE`, and `DISABLE` to BIOS actions `ASIC_PIPE_INIT`, `ASIC_PIPE_ENABLE`, or `ASIC_PIPE_DISABLE`. It skips nonzero controllers during init, calls `enable_disp_power_gating`, and resets `MASTER_UPDATE_MODE` because BIOS sets it to `2`. Bandwidth prepare and optimize both set safe display marks, then call `clk_mgr->funcs->update_clocks` with the optimize flag false or true. Construction starts from DCE110 construction, then overrides HWSEQ/HWSS function pointers. Surface reset optionally clears tiling through `mem_input_clear_tiling` and forces an immediate surface flip.

## Dependencies
It includes `dm_services.h`, `dc.h`, `core_types.h`, `clk_mgr.h`, `dce100_hwseq.h`, `resource.h`, `dce110/dce110_hwseq.h`, and DCE10 register headers. It depends on BIOS function tables, clock manager callbacks, resource context display marks, and `mem_input` function pointers.

## Integration Points
`dce100_hw_sequencer_construct` installs this generation's behavior into `dc->hwseq->funcs` and `dc->hwss`. The power-gating function integrates with AtomBIOS/display BIOS services. The surface reset helper integrates with the DCE memory input block through `pipe_ctx->plane_res.mi`.

## Risks
BIOS side effects require explicitly restoring `MASTER_UPDATE_MODE`; missing this can affect update timing. `dce100_reset_surface_dcc_and_tiling` assumes `plane_state` is valid when `mi` exists and forces an immediate flip. Bandwidth hooks depend on `clk_mgr` and safe watermark programming being available.

## Test/Build Signals
Build should resolve DCE10 register headers and DCE110 inherited functions. Runtime signals include successful pipe power gating on controller ids, correct restoration of `MASTER_UPDATE_MODE`, clock updates during bandwidth transitions, and no scanout corruption after DCC/tiling reset and forced flip.
