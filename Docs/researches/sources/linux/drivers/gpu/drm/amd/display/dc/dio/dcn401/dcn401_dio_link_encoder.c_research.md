# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_link_encoder.c

## Purpose
Implements DCN4.01 link encoder behavior. It resembles DCN32 for AUX and USB-C DP-alt capability handling while adding DCN401 backend enable control through `DIG_BE_EN_CNTL`.

## Important APIs/Data Structures
- `enc401_hw_init()` programs AUX DPHY RX/TX constants, legacy TMDS control, and AUX initialization.
- `dcn401_link_encoder_enable_dp_output()` delegates to DCN1 DP output unless VBIOS execution is avoided.
- `dcn401_link_encoder_setup()` sets `DIG_BE_MODE`, enables backend clock, and sets `DIG_BE_ENABLE`.
- `dcn401_is_dig_enabled()` requires both `DIG_BE_CLK_EN` and `DIG_BE_ENABLE`.
- `dcn401_get_dig_mode()` maps backend mode values to signal types.
- `dcn401_link_enc_funcs` binds DCN401 setup/enabled/mode functions with DCN32 alt-mode and max-link-cap helpers.

## Control Flow
Construction installs the function table, copies context, IDs, HPD, connector, feature support, and register tables, marks USB-C connectors after feature copy, maps UNIPHY A-E to preferred DIG engines, defaults HDMI 6Gbps on, queries connector speed caps when available, sets DP2/UHBR/HBR/HDMI capability bits from the result, logs failures, and applies the HDMI 2.0 debug override. Setup mode programming enables both backend clock and backend enable bits.

## Dependencies
The file depends on DCN31 and DCN32 link encoder headers, DCN401 header, register helpers, core DC types, stream encoder declarations, VBIOS types, GPIO service, DMUB-based alt-mode helpers from DCN32, and inherited link encoder helpers.

## Integration Points
It plugs into DCN401 resource construction and generic link encoder dispatch. It integrates with connector speed cap reporting, USB-C alt-mode lane clamping, DP/TMDS/MST output control, FEC, HPD, PSR, and DIO PHY muxing.

## Risks
DP enable is empty in VBIOS-bypass mode, matching DCN32 behavior. The duplicate `MIN` guard is harmless but noisy. DIG enable semantics differ from DCN35 by checking both clock and enable bits, so callers relying on `is_dig_enabled()` see stricter state.

## Test/Build Signals
Build signals include missing DCN401 mask fields or function table mismatches. Runtime signals include backend clock/enable readback, mode setup for DP/DVI/HDMI/MST, AUX init, connector speed capability import, USB-C lane clamping, and DP output behavior under debug bypass.
