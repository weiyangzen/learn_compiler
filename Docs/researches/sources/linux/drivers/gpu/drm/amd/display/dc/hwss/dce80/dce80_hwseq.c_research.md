# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce80/dce80_hwseq.c

## Purpose

This file adapts the DCE 11.0 hardware sequencer for DCE 8.0 hardware. It contains a minimal constructor that reuses the DCE 11.0 base implementation and swaps selected callbacks to shared DCE/DCE 10.0 helpers appropriate for DCE 8.0.

## Important APIs and Data Structures

- `dce80_hw_sequencer_construct(struct dc *dc)` is the only function in the file.
- It calls `dce110_hw_sequencer_construct(dc)` to install the base HWSS and private function tables.
- It overrides `dc->hwseq->funcs.enable_display_power_gating` with `dce100_enable_display_power_gating`.
- It overrides `dc->hwss.pipe_control_lock` with `dce_pipe_control_lock`.
- It overrides `dc->hwss.prepare_bandwidth` and `dc->hwss.optimize_bandwidth` with DCE 10.0 bandwidth helpers.
- It overrides `dc->hwss.clear_surface_dcc_and_tiling` with `dce100_reset_surface_dcc_and_tiling`.

## Control Flow

The constructor is linear. It first installs all DCE 11.0 behavior, then replaces only the callbacks that differ for DCE 8.0. No other local control flow or hardware programming exists in this file.

## Dependencies

- Includes `dm_services.h`, `dc.h`, `core_types.h`, and `dce80_hwseq.h`.
- Reuses shared DCE helpers from `dce/dce_hwseq.h`, base DCE 11.0 construction from `dce110/dce110_hwseq.h`, and DCE 10.0 helper declarations from `dce100/dce100_hwseq.h`.
- Includes DCE 8.0 register headers `dce/dce_8_0_d.h` and `dce/dce_8_0_sh_mask.h`, though this file does not directly access registers.

## Integration Points

- DCE 8.0 resource construction calls `dce80_hw_sequencer_construct()`.
- The installed callbacks are consumed through the common `dc->hwss` and `dc->hwseq->funcs` tables during DC initialization, context commits, bandwidth updates, and pipe locking.
- DCE 8.0 behavior remains highly coupled to DCE 11.0 base implementation because only a few callbacks are overridden locally.

## Risks

- Because the file is a thin adapter, DCE 8.0 inherits changes to DCE 11.0 sequencing by default. Any base change should be reviewed for DCE 8.0 compatibility.
- The included DCE 8.0 register headers may imply generation specificity, but no local register programming occurs here; actual generation behavior is in the chosen helper callbacks.
- Incorrect callback selection would affect power gating, bandwidth watermark handling, DCC/tiling reset, or pipe locking across all DCE 8.0 modesets.

## Test and Build Signals

- Build coverage should include `dce80_hwseq.o` and validate all reused helper prototypes.
- Runtime validation should cover DCE 8.0 display init, mode set, bandwidth clock updates, pipe lock/unlock, and surface DCC/tiling reset behavior.
- Since the file has no local branches, most failures will appear as callback behavior regressions in the reused DCE 11.0, DCE 10.0, or shared DCE code.
