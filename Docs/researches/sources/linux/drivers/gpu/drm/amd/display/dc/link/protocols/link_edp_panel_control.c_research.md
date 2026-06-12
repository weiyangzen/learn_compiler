# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_edp_panel_control.c

## Purpose
Implements eDP/internal panel control policy, including panel mode selection, AUX backlight control, panel power sequencing, ILR optimization checks, PSR setup/control, Panel Replay setup/control, ABM backlight queries, SmartMux support checks, and ASSR enablement.

## Important APIs/Data Structures
- Panel mode: `dp_get_panel_mode()` and `dp_set_panel_mode()`.
- Backlight: `edp_set_backlight_level_nits()`, `edp_get_backlight_level_nits()`, `edp_backlight_enable_aux()`, `set_default_brightness_aux()`, `edp_set_backlight_level()`, `edp_get_backlight_level()`, and `edp_get_target_backlight_pwm()`.
- Power/readiness: `edp_panel_backlight_power_on()`, `edp_set_panel_power()`, `edp_wait_for_t12()`, `edp_receiver_ready_T9()`, and `edp_receiver_ready_T7()`.
- PSR: `edp_setup_psr()`, `edp_set_psr_allow_active()`, `edp_get_psr_state()`, `edp_get_psr_residency()`, and `edp_set_sink_vtotal_in_psr_active()`.
- Replay: `edp_setup_freesync_replay()`, `edp_set_replay_allow_active()`, `edp_get_replay_state()`, `edp_send_replay_cmd()`, `edp_set_coasting_vtotal()`, `edp_replay_residency()`, and `edp_set_replay_power_opt_and_coasting_vtotal()`.

## Control Flow
Panel mode detection checks branch device identifiers, internal-display flags, and DPCD eDP capability, then writes `DP_EDP_CONFIGURATION_SET` when enabling eDP mode. Backlight code chooses VESA AUX, AMD AUX, firmware ABM, or panel-controller paths based on link capabilities and control type. Power sequencing follows VDD, HPD-ready, backlight, and DPCD RX power ordering for on/off transitions. ILR optimization reads current DPCD link settings and compares them with bandwidth-derived optimal settings. PSR and Replay setup clear sink DPCD config, populate firmware context from link/stream state, write sink configuration registers, and copy settings into DMCU/DMUB services. Runtime allow-active functions toggle firmware state and update cached link settings.

## Dependencies
- Includes DPCD, DP capability/PHY helpers, DM helpers, ASIC IDs, DMUB PSR/Replay headers, ABM, resource helpers, and panel replay helpers.
- Uses `core_link_read_dpcd()`, `core_link_write_dpcd()`, and some direct `dm_helpers_dp_*_dpcd()` calls.
- Calls HWSS hooks for power, HPD readiness, backlight, and PWM programming.

## Integration Points
- Called by link detection, eDP enable/disable, display power management, backlight IOCTL paths, PSR/Replay feature setup, and firmware command paths.
- Integrates with `dc->current_state->res_ctx.pipe_ctx[]` to find active pipes and ABM instances.
- Coordinates sink DPCD state with DMUB/DMCU firmware state.

## Risks
- This file spans many independent eDP features; changes can unintentionally couple backlight, PSR, Replay, and power sequencing.
- Some code uses direct DM helper DPCD access while other code uses `core_link_*_dpcd()`, so DPCD partition policy may be inconsistent.
- Timing-sensitive T7/T9/T12 waits and panel-specific extra delays can cause intermittent bring-up failures if altered.
- PSR/Replay setup depends on active stream/pipe mappings and firmware service availability.

## Test/Build Signals
- No unit tests are present.
- Build coverage depends on many firmware/resource interfaces being enabled.
- Runtime signals include DPCD read/write status, panel power timing, backlight changes, PSR/Replay firmware state, residency counters, and link logs.
