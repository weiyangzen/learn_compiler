# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_link_encoder.c

## Purpose
Implements DCN3.2 link encoder behavior, combining DCN3.1 PHY mux support with DCN3.2 VBIOS connector-speed capability handling and DMUB-only USB-C DP-alt queries.

## Important APIs/Data Structures
- `phy_id_from_transmitter()` maps UNIPHY A-G to DMUB PHY IDs.
- `enc32_hw_init()` programs AUX DPHY RX/TX constants, legacy `TMDS_CTL0`, and AUX initialization.
- `dcn32_link_encoder_enable_dp_output()` calls the DCN1 DP output path unless VBIOS execution is explicitly avoided.
- `query_dp_alt_from_dmub()` sends `DMUB_CMD__VBIOS_TRANSMITTER_QUERY_DP_ALT`.
- `dcn32_link_encoder_is_in_alt_mode()` and `dcn32_link_encoder_get_max_link_cap()` use DMUB query data.
- `dcn32_link_enc_funcs` is the dispatch table.

## Control Flow
Construction installs the DCN32 function table, copies initialization data, records register tables, maps UNIPHY A-E to preferred DIG engines, defaults HDMI 6Gbps on, optionally calls `get_connector_speed_cap_info()`, and overlays HBR/HDMI/UHBR capability bits. `IS_DP2_CAPABLE` is forced to one when the VBIOS query succeeds. Max link capability starts from `dcn10_link_encoder_get_max_link_cap()` and then clamps USB-C DP-alt lane count to two if DMUB reports USB sharing with non-DP4 mode.

## Dependencies
The file depends on DCN31 and DCN32 link encoder headers, DMUB service, register helpers, VBIOS connector-speed capability APIs, GPIO service, and inherited DCN1/DCN2/DCN3 helpers.

## Integration Points
It integrates with resource construction for DCN32 link encoders, DMUB DP-alt queries, DIO PHY muxing through DCN31 helper reuse, DP/HDMI/MST output dispatch, FEC, HPD, and connector capability reporting.

## Risks
`dcn32_link_encoder_enable_dp_output()` is a no-op when `avoid_vbios_exec_table` is true, so bypass-mode DP enable depends on higher layers or may be incomplete. DMUB query failure returns conservative false/no-clamp behavior depending on call site. Connector-speed caps must be present for accurate UHBR reporting.

## Test/Build Signals
Build signals include missing DMUB command fields or VBIOS capability structures. Runtime signals include AUX init, DP output under both VBIOS and bypass debug modes, USB-C lane clamping, DP2/UHBR capability exposure, and PHY mux programming.
