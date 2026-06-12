# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.c

## Purpose
Implements DCN3.1 link encoder behavior, adding DIO PHY mux control, DMUB-based USB-C DP-alt queries, DPIA enable/disable paths, and a minimal constructor on top of the DCN3 link encoder model.

## Important APIs/Data Structures
- `phy_id_from_transmitter()` maps UNIPHY A-G to DMUB PHY IDs.
- `has_query_dp_alt()` and `query_dp_alt_from_dmub()` select and issue the DMUB query command for DP-alt state.
- `dcn31_link_encoder_set_dio_phy_mux()` programs `DIO_LINK*_CNTL` encoder type and HPO encoder selections.
- `enc31_hw_init()` performs TMDS legacy setup and AUX init, leaving AUX DPHY control to DMUB/VBIOS.
- `dcn31_link_enc_funcs` overrides DP/MST enable, disable, alt-mode, max-link-cap, and PHY mux functions.

## Control Flow
Normal construction mirrors DCN3 setup, assigns preferred DIG engines A-F, queries VBIOS encoder caps, and handles the HDMI 2.0 debug override. The minimal constructor creates a DP-only encoder without a full `dc_link`. DP output enable/disable checks whether the transmitter is mappable: non-mappable paths call older DIO helpers, while DPIA paths build `dmub_cmd_dig_dpia_control_data`, resolve the active link from link encoder config, set lane/symbol-clock/FEC fields, and send a DMUB command. Alt-mode and max-link-cap first prefer DMUB query support, then fall back to legacy RDPCS register reads with Yellow Carp B0 handling.

## Dependencies
This file depends on register helpers, DC core types, link encoder interfaces, VBIOS types, GPIO service, `link_enc_cfg`, `dc_dmub_srv`, `dal_asic_id`, and `link_service`.

## Integration Points
It integrates with USB4/DPIA link assignment, DMUB command submission, DIO/HPO PHY muxing, FEC policy, and display core link capability reporting.

## Risks
DPIA command construction depends on finding the active `dc_link`; failure breaks to debugger. DP-alt fallback register paths are ASIC-revision specific. Lane count is clamped to two lanes when USB-C is active but not DP4, so stale DMUB data or wrong USB-C feature flags can under-advertise or over-advertise link capability.

## Test/Build Signals
Build signals include missing DMUB command definitions or link encoder function mismatches. Runtime signals include USB-C DP-alt detection, lane-cap clamping, DPIA SST/MST enable/disable, FEC readiness, DIO PHY mux programming, and AUX initialization.
