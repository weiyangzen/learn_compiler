# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_hwseq.c

## Purpose
This file implements DCN 3.0 hardware sequencing for color state logging/programming, writeback, hardware initialization, infoframes, dynamic metadata, MALL idle power optimization, bandwidth preparation, pending-update waits, and underflow debug capture.

## Important APIs/Data Structures
Important exports include `dcn30_log_color_state`, `dcn30_set_blend_lut`, `dcn30_set_input_transfer_func`, `dcn30_program_gamut_remap`, `dcn30_set_output_transfer_func`, writeback helpers, `dcn30_init_hw`, `dcn30_set_avmute`, `dcn30_update_info_frame`, `dcn30_program_dmdata_engine`, `dcn30_apply_idle_power_optimizations`, `dcn30_does_plane_fit_in_mall`, `dcn30_hardware_release`, `dcn30_prepare_bandwidth`, `dcn30_wait_for_all_pending_updates`, and `dcn30_get_underflow_debug_data`. It uses `dc`, `resource_pool`, `pipe_ctx`, `dpp`, `mpc`, `dwbc`, `mcif_wb`, `timing_generator`, `hubbub`, `dc_state`, DMUB command unions, and color transfer-function structures.

## Control Flow
Color paths translate distributed curves into hardware PWL parameters, program DPP degamma/gamma correction and blend LUTs, and program MPC shaper/3DLUT/output gamma for top pipes. Writeback maps stream writeback info to MPCC instances, warms MCIF buffers for VM, configures MCIF arbitration, and enables/updates/disables DWB. Hardware init initializes clocks, DCCG, BIOS state, memory low power, links, DP blanking, pipe power gating, audio, panel control, ABM, clock gating, watermarks, pstate controls, CRB, and DMUB capability discovery. Idle power optimization chooses no-memory-request or MALL caching modes and sends DMUB commands; disable sends a disallow command.

## Dependencies
The file depends on DCN30 DPP/MPC/resource definitions, DCN20 sequencing, DCE HWSEQ, DCCG, clock manager, hubp/hubbub, timing generator, OPP, MCIF writeback, DMUB service, link service, DPCD definitions, and state helpers. It uses register-helper macros for direct memory/power control.

## Integration Points
`dcn30_init.c` installs these routines into public and private HWSS tables. Later DCN301, DCN302, DCN303, DCN31, and DCN314 variants reuse many DCN30 functions. Generic DC apply, color, writeback, metadata, boot, bandwidth, and debug paths call these hooks indirectly.

## Risks
The code sequences many hardware blocks and firmware commands; ordering errors can cause boot failures, stale link state, pstate hangs, or MALL eligibility mistakes. MALL timing math has ASSERT paths for out-of-range delay. Writeback depends on correct MPCC source-plane mapping. Color programming has fallback behavior when 3DLUT/RMU acquisition fails.

## Test/Build Signals
Build signals include prototype/function-pointer validation and structure layout checks. Runtime signals include DCN30 boot, color pipeline tests, writeback enable/update/disable, HDMI/DP infoframes, dynamic HDR metadata, MALL idle optimization, pstate delegation, underflow debug collection, and pending-update timeout behavior.
