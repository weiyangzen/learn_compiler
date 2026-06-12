# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_hwseq.c

## Purpose

This file implements the DCN 3.2 hardware sequencer operations used by AMD Display Core to initialize display hardware, manage display pipe programming, control power gating, program DSC/ODM paths, handle MALL/CAB scanout optimizations, and coordinate SubVP/phantom-pipe workflows. It is the behavior provider behind many callbacks installed by `dcn32_init.c`.

## Important APIs and Data Structures

- `dcn32_init_hw()` performs DCN32 hardware bring-up: clocks, DCCG, BIOS golden init, link encoder state discovery, pipe shutdown or seamless boot handling, audio/panel/ABM init, DIO memory control, watermarks, p-state setup, CRB/request-limit programming, and DMUB capability discovery.
- `dcn32_dsc_pg_control()`, `dcn32_dsc_pg_status()`, and `dcn32_update_dsc_pg()` control DSC power domains `DOMAIN16` through `DOMAIN19`, using `DC_IP_REQUEST_CNTL` and PG status polling.
- `dcn32_enable_power_gating_plane()` and `dcn32_hubp_pg_control()` configure force-on and gate state for HUBP and DSC domains.
- `dcn32_apply_idle_power_optimizations()` calculates CAB/MALL eligibility and sends `DMUB_CMD__CAB_FOR_SS` commands.
- `dcn32_commit_subvp_config()`, `dcn32_subvp_pipe_control_lock()`, `dcn32_program_mall_pipe_config()`, `dcn32_update_mall_sel()`, and phantom stream helpers implement SubVP and MALL-related programming.
- `dcn32_set_input_transfer_func()`, `dcn32_set_output_transfer_func()`, `dcn32_set_mcm_luts()`, and `dcn32_set_mpc_shaper_3dlut()` program DPP/MPC color transforms and LUTs.
- `dcn32_update_dsc_on_stream()`, `dcn32_update_odm()`, `dcn32_calculate_dccg_k1_k2_values()`, and `dcn32_calculate_pix_rate_divider()` coordinate DSC, ODM combine, timing generator, DCCG, and stream encoder requirements.
- Core structures include `struct dc`, `struct dc_state`, `struct pipe_ctx`, `struct resource_pool`, `struct dce_hwseq`, `struct hubp`, `struct dpp`, `struct mpc`, `struct dccg`, `struct display_stream_compressor`, and DMUB command unions.

## Control Flow

Hardware initialization starts by initializing clocks and DCCG, running BIOS golden init when needed, setting low-power defaults, deriving reference clocks from VBIOS, initializing link encoders, enabling plane power gating, blanking DP outputs, then either preserving seamless boot resources or resetting pipes. It then initializes audio, panel controls, ABM, DIO memory, clock gating, watermarks, p-state controls, CRB, request limits, and DMUB capability state.

Power-gating helpers generally guard on debug flags, ensure IP request control is enabled when needed, write the relevant PG register, wait for the PG FSM status, and restore request control. DSC update flow gates or ungates only resources tracked in `context->res_ctx.is_dsc_acquired`.

MALL/CAB idle optimization first rejects unsupported PSR/multi-stream combinations, then either sends a no-memory-request DMUB command or calculates required cache ways, checks stereo/TMZ exclusions, and sends a fit-in-CAB command. Disable sends a synchronous no-idle-optimization command.

SubVP control scans pipe contexts for main/phantom state, sends a DMUB SubVP command, optionally acquires a DMUB hardware lock around critical updates, mirrors main viewport changes into phantom pipes, and forces phantom pipes to take full enable update flags when needed.

ODM and DSC programming compute the ODM pipe chain, configure TG ODM combine or bypass, enable OPP clocks, configure DSC per ODM slice, and update OPTC DSC mode. Pixel-rate divider selection depends on signal type, YCbCr 4:2:0, two-pixels-per-container timing, ODM factor, and DP DIG divider policy.

## Dependencies

The file depends heavily on AMD DC infrastructure: `core_types.h`, `resource.h`, DCE/DCN hardware sequencer headers, `dccg`, `hubp`, `dchubbub`, `timing_generator`, `opp`, `ipp`, `mpc`, `mcif_wb`, `dc_dmub_srv`, link services, DSC, DMUB hardware lock manager, and DC state helpers. Register access is through `reg_helper.h` macros and the `dce_hwseq` register tables.

## Integration Points

- `dcn32_init.c` installs these functions into `dc->hwss` and `dc->hwseq->funcs`.
- Resource construction must provide working `dccg`, `hubbub`, `hubp`, `dpp`, `opp`, `mpc`, `dsc`, audio, ABM, panel, link encoder, and DMUB service function tables.
- DMUB firmware consumes CAB, SubVP, hardware-lock, idle-optimization, and capability query commands.
- Link HWSS and link service callbacks own low-level DP/eDP/TMDS output programming while this file sequences their use.
- DML/bandwidth state in `dc_state->bw_ctx` feeds MALL allocation, p-state support, compbuf size, and clock updates.

## Risks

- Power gating is register-order sensitive; incorrect debug flag handling, domain instance mapping, or missing status waits can leave DSC/HUBP domains inaccessible.
- Several flows assume valid pipe-resource relationships, especially `hubp->inst`, `opp->inst`, DSC instance, and ODM chain consistency.
- CAB/MALL decisions depend on accurate byte and cache-way accounting; underestimation can cause scanout failures, while over-conservatism loses power savings.
- SubVP locking and phantom stream transitions are timing-sensitive and interact with DMUB firmware, vblank/vactive waits, and immediate flips.
- DSC clock selection has a workaround for low pixel clocks; changing thresholds or DCCG support checks risks register access hangs.
- `dcn32_subvp_pipe_control_lock()` uses a pipe type variable computed in one loop and referenced in an unlock loop, so edits should be careful to avoid stale classification errors.

## Test and Build Signals

- Build coverage should include the AMD display driver with DCN32 enabled and warnings enabled for function-pointer signature mismatches.
- Runtime signals include successful boot/resume, no DSC PG timeout logs, no DMUB command failures, no pipe underflow, correct seamless boot behavior, and stable eDP backlight control.
- Display scenarios to exercise include DP, eDP, TMDS, DSC on/off, ODM combine changes, DP 128b/132b, YCbCr 4:2:0, SubVP with phantom pipes, FPO, PSR-disabled MALL scanout, stereo/TMZ exclusion, and link disable with SYMCLK reference counts.
