# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_link_encoder.c

## Purpose
This file implements the DCN10 link encoder: output validation, DIG mode setup, PHY enable/disable, DisplayPort training/test patterns, MST allocation table programming, HPD/AUX setup, PSR helper programming, and construction.

## Important APIs/Data Structures
The central function table is `dcn10_lnk_enc_funcs`. Public operations include `dcn10_link_encoder_validate_output_with_stream`, `dcn10_link_encoder_hw_init`, `dcn10_link_encoder_setup`, TMDS/DP enable paths, `dcn10_link_encoder_dp_set_lane_settings`, `dcn10_link_encoder_dp_set_phy_pattern`, MST allocation update, HPD control, and max-link-cap query. It uses `struct dcn10_link_encoder`, `struct bp_transmitter_control`, `struct dc_link_settings`, and lane/training structures.

## Control Flow
Validation dispatches by stream signal and checks pixel encoding, color depth, EDID TMDS limits, HDMI 2.0 debug disabling, and DP YCbCr420 support. Hardware init calls the VBIOS transmitter table, initializes AUX, and associates HPD. Enable paths configure lanes and call VBIOS transmitter control. DP pattern setup switches among training patterns, PRBS, D102, custom 80-bit, compliance patterns, and video passthrough. MST allocation fills four SAT rows and polls update/keepout bits. Construction fills the base encoder, maps transmitter to preferred DIG engine, reads VBIOS capability info, and applies debug overrides.

## Dependencies
The file depends on register helpers, BIOS interfaces, `link_encoder.h`, `stream_encoder.h`, `dc_bios_types.h`, `gpio_service_interface.h`, and the matching header. It relies heavily on VBIOS callbacks and GPIO services.

## Integration Points
This is a concrete implementation of the generic `link_encoder` interface used by link training, mode validation, HPD management, MST payload programming, and encoder resource construction. DCN20 reuses many of these functions.

## Risks
Many paths assume VBIOS command tables succeed; failures log and break to debugger. Packet/test-pattern programming relies on exact register sequencing. `dcn10_get_dig_mode` maps mode value 1 to DisplayPort even setup writes value 0 for DP SST, so callers must interpret results cautiously. Fixed retry loops can miss slow hardware.

## Test/Build Signals
Build requires the extensive field list in `dcn10_link_encoder.h`. Runtime signals include valid mode filtering, successful VBIOS transmitter calls, DP link training, HPD state/filter behavior, MST ACT completion, and expected electrical test patterns.
