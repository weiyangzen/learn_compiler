# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn321/dcn321_dio_link_encoder.c

## Purpose
Implements the DCN3.21 link encoder constructor and function table. It is a compact variant that reuses DCN32 hardware init and DP enable behavior, DCN31 DIO PHY muxing, and older DCN link helpers for most operations.

## Important APIs/Data Structures
- `dcn321_link_enc_funcs` maps generic link encoder callbacks to `enc32_hw_init`, `dcn32_link_encoder_enable_dp_output`, DCN1/DCN2 helpers, DCN31 PHY mux, and DCN20 alt-mode/link-cap helpers.
- `dcn321_link_encoder_construct()` initializes the embedded `dcn10_link_encoder`.
- `bp_connector_speed_cap_info` supplies HBR, HDMI 6Gbps, and UHBR capability bits through `get_connector_speed_cap_info()`.

## Control Flow
Construction assigns function table, context, IDs, HPD, connector, feature, transmitter, output signal mask, and register tables. It attempts to set `DP_IS_USB_C` when the connector ID is USBC, maps UNIPHY A-E to preferred DIG engines, defaults HDMI 6Gbps on, optionally queries connector speed caps, sets DP2 capable on successful query, overlays HBR/UHBR/HDMI bits, logs VBIOS failures, and applies `hdmi20_disable`.

## Dependencies
The file depends on DCN321, DCN31, and DCN32 link encoder headers, register helpers, core DC types, VBIOS types, GPIO service, and inherited link encoder helpers.

## Integration Points
It plugs into DCN321 resource construction and display core link management. Its function table participates in DP/TMDS/MST enablement, FEC, HPD, DIO muxing, and capability reporting.

## Risks
The code sets `DP_IS_USB_C` before assigning `enc10->base.features = *enc_features`, so the connector-derived USB-C flag can be overwritten by the copied feature struct. The function table uses DCN20 alt-mode/max-cap helpers rather than the DMUB-based DCN32 variants, which may be intentional for this ASIC but is a key integration distinction.

## Test/Build Signals
Build signals include unresolved DCN32/DCN31 helper references. Runtime signals include connector speed cap propagation, DP2/UHBR capability reporting, USB-C feature flag correctness, DP output, MST, HPD, FEC, and DIO PHY mux behavior.
