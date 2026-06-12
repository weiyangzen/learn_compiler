# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn30/dcn30_fpu.h

## Purpose
This header declares the DCN 3.0 floating-point bandwidth, watermark, clock, DLG, writeback, and bounding-box helper APIs implemented in `dcn30_fpu.c`. It is the exported contract used by DCN 3.0 resource and clock-manager code that must enter FPU-enabled display calculations.

## Important APIs/Data Structures
- Declares writeback and MCIF helpers: `dcn30_fpu_populate_dml_writeback_from_context()` and `dcn30_fpu_set_mcif_arb_params()`.
- Declares watermark and DLG helpers: `dcn30_fpu_update_soc_for_wm_a()` and `dcn30_fpu_calculate_wm_and_dlg()`.
- Declares clock and bounding-box helpers: `dcn30_fpu_update_dram_channel_width_bytes()`, `dcn30_fpu_update_max_clk()`, `dcn30_fpu_get_optimal_dcfclk_fclk_for_uclk()`, and `dcn30_fpu_update_bw_bounding_box()`.
- Declares firmware/dummy p-state and watermark table helpers: `dcn30_find_dummy_latency_index_for_fw_based_mclk_switch()` and `dcn3_fpu_build_wm_range_table()`.
- Declares BIOS patch hook `patch_dcn30_soc_bounding_box()`.
- Types referenced by the prototypes include `struct dc`, `struct dc_state`, `struct resource_context`, `display_e2e_pipe_params_st`, `struct mcif_arb_params`, `struct display_mode_lib`, `struct dc_bounding_box_max_clk`, `struct clk_bw_params`, and `struct clk_mgr`.

## Control Flow
- The header itself has no runtime flow.
- Typical integration starts with bounding-box and clock updates, then DML pipe/writeback population, bandwidth validation, watermark/DLG calculation, and MCIF/writeback arbitration programming.
- Firmware-based MCLK switching paths can call the dummy latency search during watermark calculation.

## Dependencies
- Includes `core_types.h` for DC core structures used by the prototypes.
- Includes `dcn20/dcn20_optc.h`, which supplies timing-controller related definitions required by the surrounding DCN display code.
- Depends on DML pipe types and clock/bandwidth structures being visible through included DC headers or prior includes at call sites.

## Integration Points
- Used by DCN 3.0 resource construction, validation, and clock-manager code to access FPU-only calculation routines.
- Bridges core DC state (`struct dc`, `struct dc_state`) with DML structures (`display_mode_lib`, `display_e2e_pipe_params_st`) and firmware-facing watermark tables.
- The prototypes are part of the boundary between generic DCN resource logic and DCN 3.0-specific SoC/IP modeling.

## Risks
- These APIs must be called with FPU access enabled, as enforced in the implementation; the header does not express that requirement in types.
- Pointer parameters are mostly raw output or in/out buffers, so callers must provide correctly sized pipe arrays, clock arrays, and initialized bandwidth structures.
- Signature drift between this header and resource callers can break several DCN 3.0 initialization and validation paths at compile time.
- Some APIs mutate global DCN 3.0 bounding-box state through their implementation, so callers should not treat them as pure calculations.

## Test/Build Signals
- Build signal: DCN 3.0 objects should compile with this header and link against `dcn30_fpu.c`.
- Integration signal: resource and clock-manager code can call these declarations without duplicate or missing prototype warnings.
- Runtime signal: successful mode validation should show coherent watermarks, updated clock limits, writeback arbitration data, and DLG programming after these APIs are invoked.
