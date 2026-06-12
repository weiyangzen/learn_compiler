# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_link_encoder.c

## Purpose
`dce_link_encoder.c` implements the DCE link encoder backend for digital and analog display outputs. It validates stream timings, initializes PHY/AUX/HPD state, calls VBIOS transmitter and DAC command tables, programs DP training/test patterns, configures MST payload allocation, maps DIG backends to frontends, and exposes these operations through `struct link_encoder_funcs`.

## Important APIs/Data Structures
- Function tables: `dce110_lnk_enc_funcs`, `dce110_lnk_enc_funcs_no_hpd`, and SI-only DCE60 variants.
- VBIOS wrappers: `link_transmitter_control()` and `link_dac_encoder_control()`.
- Validation entry points: `dce110_link_encoder_validate_output_with_stream()`, `dce110_link_encoder_validate_dvi_output()`, `dce110_link_encoder_validate_dp_output()`, and private HDMI/RGB validators.
- Setup/enable/disable APIs: `dce110_link_encoder_hw_init()`, `dce110_link_encoder_setup()`, `dce110_link_encoder_enable_tmds_output()`, `dce110_link_encoder_enable_dp_output()`, `dce110_link_encoder_enable_dp_mst_output()`, `dce110_link_encoder_enable_lvds_output()`, `dce110_link_encoder_enable_analog_output()`, and `dce110_link_encoder_disable_output()`.
- DP helpers: `dce110_link_encoder_dp_set_lane_settings()`, `dce110_link_encoder_dp_set_phy_pattern()`, `dce110_link_encoder_set_dp_phy_pattern_training_pattern()`, and pattern-specific helpers for D102, symbol error, PRBS7, custom 80-bit, CP2520, and video passthrough modes.
- MST helper: `dce110_link_encoder_update_mst_stream_allocation_table()` fills up to four stream allocation rows and triggers SAT update.
- HPD helpers: `dce110_link_encoder_enable_hpd()`, `dce110_link_encoder_disable_hpd()`, `dce110_get_hpd_state()`, and `dce110_program_hpd_filter()`.
- Constructors/destructor: `dce110_link_encoder_construct()`, SI-only `dce60_link_encoder_construct()`, and `dce110_link_encoder_destroy()`.

## Control Flow
Construction stores context, encoder IDs, connector metadata, feature flags, register tables, AUX/HPD tables, and preferred DIG engine based on transmitter. It also queries VBIOS encoder capabilities to override HBR2/HBR3/HDMI 6G support and selects a function table with or without HPD operations.

Hardware initialization first initializes analog DAC state when present, returns early for analog-only connectors, then runs a VBIOS transmitter init command, optionally initializes AUX, and associates HPD with the DIG backend. Output enable paths program DP lane count/scrambler when needed, fill `bp_transmitter_control`, and dispatch to VBIOS. Output disable first disables DAC if applicable, skips inactive digital encoders, calls VBIOS transmitter disable, and resets DP training/panel state for DP signals.

DP training and compliance paths directly program DPHY, PRBS, framing, scrambler, and training-complete registers. MST allocation writes SAT entries, triggers `DP_MSE_SAT_UPDATE`, then polls until update and keepout bits clear. HPD state/filter paths use GPIO locking APIs rather than direct register-only access.

## Dependencies
- Includes `reg_helper.h`, `core_types.h`, `link_encoder.h`, `dce_link_encoder.h`, `stream_encoder.h`, `dc_bios_types.h`, and `gpio_service_interface.h`.
- Includes generated DCE 11 register definition, mask, and enum headers.
- Relies on `dc_bios->funcs->transmitter_control`, `dc_bios->funcs->encoder_control`, and `get_encoder_cap_info`.
- Uses display core types such as `dc_stream_state`, `dc_crtc_timing`, `dc_link_settings`, `dc_lane_settings`, `link_mst_stream_allocation_table`, and `encoder_set_dp_phy_pattern_param`.
- SI-specific behavior is compiled under `CONFIG_DRM_AMD_DC_SI`.

## Integration Points
- Resource construction code instantiates `struct dce110_link_encoder` and exposes only the embedded `struct link_encoder`.
- Link training uses `dp_set_lane_settings()` and `dp_set_phy_pattern()` callbacks from this file.
- Mode validation uses `validate_output_with_stream()` before a stream can be driven by the encoder.
- MST topology programming routes through `update_mst_stream_allocation_table()`, which consumes `struct stream_encoder` IDs.
- HPD detection and debounce integrate with DAL GPIO IRQ helpers.
- PSR setup calls the DPHY fast training and secondary packet callbacks.

## Risks
- This file mixes VBIOS command-table side effects with direct register programming; incorrect sequencing can leave PHY, RX, or training state inconsistent.
- Many paths assume generation-specific register availability. The DCE60 variants skip scrambler programming where the register does not exist, while newer paths directly touch `DP_DPHY_SCRAM_CNTL`.
- The visible source contains duplicated local declarations in `dce110_link_encoder_enable_dp_output()` (`struct bp_transmitter_control cntl = { 0 };` appears twice), which is a compile-time risk in this snapshot.
- `dce110_link_encoder_enable_hpd()` reads the HPD enable bit from an initialized zero variable instead of the register value before conditionally setting `DC_HPD_EN`; that makes the check ineffective in the visible code.
- MST programming handles four allocation rows and comments mention a three-pipe CZ limit; callers must not assume arbitrary stream counts are represented in hardware.
- DP pattern programming has compliance-specific magic values and relies on panel mode setup; regressions are likely to show only on electrical test or specific eDP/DP sinks.

## Test/Build Signals
- Compile coverage should include regular DCE110 paths, no-HPD construction, and `CONFIG_DRM_AMD_DC_SI` DCE60 variants.
- Link validation can be exercised by DVI, HDMI, DP, eDP/LVDS, RGB, and virtual stream modes.
- Runtime signals include VBIOS command return codes, `DC_LOG_ERROR`/`DC_LOG_WARNING`, `BREAK_TO_DEBUGGER()`, MST SAT polling timeout behavior, HPD GPIO reads, and successful DP training/pattern transitions.
