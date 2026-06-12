# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/calcs/dcn_calcs.c

## Purpose

This file is the legacy DCN1 bandwidth-calculation integration layer for AMD Display Core. It carries spreadsheet-derived DCN1 SOC/IP defaults, translates `pipe_ctx` display state into bandwidth-model inputs, runs the DCN bandwidth formulas, and writes the resulting clocks, watermarks, DLG/TTU/RQ registers, and pipe-split decisions back into `dc_state`.

The file explicitly notes that much of the algorithm is hardware-engineer "HW gospel" and intentionally does not follow normal kernel style. That makes it a compatibility-sensitive bridge between Display Core resource state and the generated/ported DCN calculation routines.

## Important APIs/Data Structures

- `dcn10_soc_defaults`: default `struct dcn_soc_bounding_box` for DCN1/Raven-class timing, bandwidth, voltage, PHY, fabric, latency, and memory-channel assumptions.
- `dcn10_ip_defaults`: default `struct dcn_ip_params` for DCN1 display IP limits such as ROB/DET buffers, chunk sizes, line-buffer behavior, max DPP/writeback counts, scaler throughput, PTE behavior, and startup constraints.
- `swizzle_mode_to_macro_tile_size()`: public helper mapping DC swizzle modes to DML macro tile sizes.
- `dcn_validate_bandwidth()`: primary validation/programming API. It consumes `dc`, `dc_state`, and `dc_validate_mode`, runs bandwidth support checks, and optionally programs derived bandwidth context.
- `dcn_bw_update_from_pplib_fclks()` and `dcn_bw_update_from_pplib_dcfclks()`: patch the SOC bounding box from PPLib/SMU clock tables.
- `dcn_get_soc_clks()`: exposes minimum FCLK/DCFCLK/SOCCLK values in kHz.
- `dcn_bw_notify_pplib_of_wm_ranges()`: reports DCN1 watermark range programming to PPLib/SMU.
- `dcn_bw_sync_calcs_and_dml()`: copies the legacy DCN1 `dcn_soc`/`dcn_ip` fields into the `display_mode_lib` SOC/IP structures.

Key internal helpers convert DC state into model terms: `tl_sw_mode_to_bw_defs()`, `tl_lb_bpp_to_int()`, `tl_pixel_format_to_bw_defs()`, `pipe_ctx_to_e2e_pipe_params()`, `dcn_bw_calc_rq_dlg_ttu()`, `split_stream_across_pipes()`, and bounding-box policy hacks.

## Control Flow

`dcn_validate_bandwidth()` starts with trace setup and optional debug-registry overrides. It clears `context->dcn_bw_vars`, copies SOC/IP values from `dc->dcn_soc` and `dc->dcn_ip`, fills per-voltage clock and bandwidth arrays, then iterates active pipes while skipping secondary split pipes. For each active stream it populates timing, output format, viewport, scaler, DCC, tiling, pixel format, line-buffer, and rotation fields. No-plane streams are validated with a capped 1080p source assumption so output timing can be accepted even without a full native source plane.

After the input pass, the function calls the generated/ported calculation routines in order: `scaler_settings_calculation()`, `mode_support_and_system_configuration()`, `display_pipe_configuration()`, and `dispclkdppclkdcfclk_deep_sleep_prefetch_parameters_watermarks_and_performance_calculation()` when programming is requested. It also applies local pipe-split policy workarounds before support calculation. If validation succeeds in programming mode, it writes clocks and watermark set A through D into `context->bw_ctx.bw.dcn`, computes DPP clock from the DISPCLK/DPPCLK ratio, updates maximum supported DPP clock for the selected voltage level, and calculates per-pipe DLG/TTU/RQ programming.

Pipe split handling is integrated into the programming pass. If the model requires two DPPs or certain stereo split cases, it either updates an existing bottom pipe or finds and clones a free secondary pipe with `split_stream_across_pipes()`. If a previously split pipe is no longer needed, it unlinks and clears the secondary pipe. `dcn_bw_calc_rq_dlg_ttu()` then converts the pipe context into DML1 E2E pipe parameters and invokes DML1 RQ/DLG extraction helpers.

## Dependencies

The file depends on Display Core core types and resources via `dm_services.h`, `dc.h`, `resource.h`, and `resource/dcn10/dcn10_resource.h`. It uses DCN1 hubbub hooks for DCC capability, DML1 request/dialog calculation from `dml/dml1_display_rq_dlg_calc.h`, generated calculation routines from `dcn_calc_auto.h`, math helpers from `dcn_calc_math.h`, and ASIC revision helpers from `dal_asic_id.h`.

Important external callbacks and macros include `resource_build_scaling_params()`, `resource_find_free_secondary_pipe_legacy()`, hubbub `dcc_support_pixel_format()`, `BW_VAL_TRACE_*`, `PERFORMANCE_TRACE_*`, `DC_LOG_BANDWIDTH_CALCS`, `ASSERT`, and `BREAK_TO_DEBUGGER`.

## Integration Points

The main integration surface is `dc_state`: validation reads `context->res_ctx.pipe_ctx`, stream timing, plane state, scaler data, tiling, and debug policy, then writes `context->bw_ctx.bw.dcn`, `context->bw_ctx.dml.soc`, per-pipe `pipe_dlg_param`, `dlg_regs`, `ttu_regs`, `rq_regs`, and `dml_*` scratch fields. It may also mutate the resource graph by adding or removing secondary split pipes.

Clock and power-management integration happens through PPLib/SMU-facing helpers. `dcn_bw_update_from_pplib_*()` imports dynamic clock information into the bounding box, while `dcn_bw_notify_pplib_of_wm_ranges()` programs reader/writer watermark ranges through `pp_smu_funcs_rv::set_wm_ranges`. Debug/registry overrides enter through `dc->debug` and can change latency, bandwidth, pipe split, and minimum clock behavior.

`dcn_bw_sync_calcs_and_dml()` is the bridge that keeps the legacy `dcn_soc`/`dcn_ip` structs and `dc->dml` structs aligned, which is critical because this file uses both the older generated formulas and DML1 RQ/DLG helpers.

## Risks

The file is sensitive to unit conversions: SOC defaults are largely MHz/us/GB/s, clocks are written as kHz in bandwidth context, watermarks are converted from us to ns, and PPLib ranges mix kHz and MHz. Incorrect conversion would directly affect clock programming and underflow safety.

Pipe splitting mutates `pipe_ctx` links and resource pointers during validation/programming. Bugs in split/merge conditions can leave stale `top_pipe`/`bottom_pipe`, plane resource, or stream resource state. The code has special handling for tiny planes, stereo planes, rotation, and existing split pipes, all of which are regression-prone.

Many pixel-format, swizzle, and chroma mappings have fallback defaults or assertions for unsupported cases. New formats or tiling modes can silently validate as `dm_444_32`/4KB in some paths or assert in others. The DCC path intentionally sometimes assumes DCC support even if the current plane has DCC disabled to avoid recalculating watermarks, so changes to optimized watermark behavior need care.

The calculation order is important. Local "hack" functions alter the bounding box before mode support calculation, and the DPM0 SR latency override reruns mode support. Refactoring those calls can change voltage-level selection and split decisions.

## Test/Build Signals

Useful build signals are successful compilation of the AMDGPU display stack with DCN enabled and no unresolved symbols from `dcn_calc_auto`, DML1 RQ/DLG, or resource helpers. Because this file uses floating-point-like calculations and legacy generated code, compiler warnings around type conversions, unreachable switch defaults, and struct layout changes are especially relevant.

Runtime validation signals include successful modesets through `dcn_validate_bandwidth()`, stable pipe split/merge behavior when enabling high pixel clock or scaled planes, correct watermark programming through PPLib/SMU, and no bandwidth validation warnings in `DC_VALIDATE_MODE_AND_PROGRAMMING`. Display stress cases should include no-plane streams, DCC on/off flips, YUV420 formats, rotated planes, stereo planes, one-channel versus two-channel memory configurations, and debug policy overrides.
