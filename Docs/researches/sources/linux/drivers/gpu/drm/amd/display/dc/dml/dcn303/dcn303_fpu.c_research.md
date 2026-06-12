# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn303/dcn303_fpu.c

## Purpose
This file defines DCN 3.03 Display Mode Library IP/SoC parameters and FPU routines for updating the bandwidth bounding box. It is structurally close to the DCN 3.02 implementation but carries DCN 3.03-specific capabilities, latency values, and clock-state handling.

## Important APIs/Data Structures
- Public APIs: `dcn303_fpu_update_bw_bounding_box()` and `dcn303_fpu_init_soc_bounding_box()`.
- Global DML tables: `dcn3_03_ip` and `dcn3_03_soc`.
- Internal helper: `dcn303_get_optimal_dcfclk_fclk_for_uclk()` computes DCFCLK/FCLK targets from memory bandwidth assumptions.
- Important policy values include DCFCLK STA targets `{694, 875, 1000, 1200}`, DML project `DML_PROJECT_DCN30`, and a small-channel post-pass that lowers DCFCLK/FCLK to 100 MHz for some low DRAM-speed states.

## Control Flow
`dcn303_fpu_update_bw_bounding_box()` updates memory channel metadata from BIOS, refreshes VCO speed, and, when memory clock data is present, scans the clock table for maximum clocks. It adapts the DCFCLK target list to the maximum DCFCLK, calculates optimal DCFCLK for each UCLK state, calculates a matching UCLK for each STA target, merges the two sequences into final DML clock states, and writes the global SoC clock limits.

Compared with DCN 3.02, the UCLK-for-target loop includes a fallback for the case where every optimal DCFCLK is lower than a STA target: it assigns the maximum UCLK. After populating states, a channel-count-sensitive pass may force DCFCLK and FCLK to 100 MHz for DRAM speeds between 1500 and 1700 MTS on systems with up to four channels. The function then reinitializes `dc->dml` and the current state's DML context.

`dcn303_fpu_init_soc_bounding_box()` imports BIOS latency values for DRAM clock change and self-refresh.

## Dependencies
- Includes `resource.h`, `clk_mgr.h`, `dcn20/dcn20_resource.h`, `dcn303/dcn303_resource.h`, `dml/dcn20/dcn20_fpu.h`, and `dcn303_fpu.h`.
- Depends on BIOS VRAM metadata, clock-manager DPM tables, DML initialization, and `dc_assert_fp_enabled()`.

## Integration Points
- Used by DCN 3.03 resource/bandwidth initialization paths to specialize DML for the detected platform.
- Updates both global DML defaults and current-state DML state, making it part of active validation handoff.
- Reuses DCN 3.0 DML equations while substituting DCN 3.03 IP capability limits such as two DSC engines, two OTGs/DPPs, and no ODM 4-to-1 support.

## Risks
- Mutable global SoC/IP state means updates are not isolated per `dc` instance.
- The clock-table scan uses `MAX_NUM_DPM_LVL` rather than `num_entries`, so unused entries must be zeroed and structurally valid.
- The special low-channel, low-DRAM-speed DCFCLK/FCLK override is platform policy embedded in a generic update function; regressions could be hard to diagnose from DML output alone.
- If entry-zero memory clock is absent, the function skips clock-limit synthesis and DML reinitialization.
- Too many synthesized states trigger an assertion and return early.

## Test/Build Signals
- Build must resolve DCN 3.03 resource declarations and shared DCN 2.0 FPU helper functions.
- Useful tests include low-bandwidth configurations where optimal DCFCLK is below all STA targets, systems with `num_chans <= 4`, missing BIOS channel metadata, and clock tables with incomplete optional clocks.
- Runtime validation should confirm DML reinitialization for both `dc->dml` and `dc->current_state->bw_ctx.dml` when a current state exists.
