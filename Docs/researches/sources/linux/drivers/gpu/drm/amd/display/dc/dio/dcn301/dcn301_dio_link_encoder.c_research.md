# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn301/dcn301_dio_link_encoder.c

## Purpose
Implements the DCN3.01 link encoder constructor and function table. It is a narrow variant of the DCN3 link encoder that keeps most operations inherited while using DCN3 hardware initialization and DCN3.01-specific VBIOS capability handling.

## Important APIs/Data Structures
- `dcn301_link_enc_funcs` maps generic link encoder operations to inherited helpers, including `enc3_hw_init`, DCN2 DP output, DCN1 MST/TMDS/disable, FEC, HPD, PSR, and DCN2 USB-C/link-cap helpers.
- `dcn301_link_encoder_construct()` initializes the embedded `dcn10_link_encoder`.
- `bp_encoder_cap_info` contributes HBR2, HBR3, HDMI 6Gbps, and USB-C flags.

## Control Flow
Construction installs `dcn301_link_enc_funcs`, copies context, encoder ID, HPD, connector, feature, and transmitter state, sets supported output signal bits, saves register/mask tables, maps UNIPHY A-G to preferred DIG A-G, enables HDMI 6Gbps by default, queries VBIOS `get_encoder_cap_info()`, and applies returned capability flags. A failed VBIOS query logs a warning; `hdmi20_disable` clears HDMI 6Gbps support.

## Dependencies
The file depends on `reg_helper.h`, core DC types, `link_encoder.h`, `stream_encoder.h`, `dc_bios_types.h`, GPIO service definitions, and inherited DCN1/DCN2/DCN3 link encoder functions.

## Integration Points
It plugs into the display resource layer for DCN3.01 hardware. Its function table is used by display core link management for output validation, DP/TMDS enablement, MST allocation, HPD control, FEC, and capability reporting.

## Risks
The implementation is mostly glue, so risk concentrates in choosing the correct inherited helper for DCN3.01 hardware. Unlike DCN3.0, the validation entry uses `dcn10_link_encoder_validate_output_with_stream()` directly, and VBIOS capabilities do not include DP2/UHBR bits here.

## Test/Build Signals
Build signals include unresolved inherited function names or function-table type mismatches. Runtime signals include correct preferred DIG assignment, VBIOS capability propagation, HDMI 2.0 debug override behavior, DP output training, MST, FEC, and HPD operation.
