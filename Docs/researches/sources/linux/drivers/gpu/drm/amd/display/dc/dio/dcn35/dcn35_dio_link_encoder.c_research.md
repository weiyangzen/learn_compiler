# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn35/dcn35_dio_link_encoder.c

## Purpose
Implements DCN3.5 link encoder behavior. It updates DIG enable/mode programming to `DIG_BE_CLK_CNTL`, adds fine-grain clock-gating control, supports unified/non-unified link encoder assignment paths, and exposes explicit DPIA enable/disable operations.

## Important APIs/Data Structures
- `dcn35_is_dig_enabled()` reads `DIG_BE_CLK_EN`.
- `dcn35_get_dig_mode()` maps `DIG_BE_MODE` values to DP, DVI, HDMI, MST, or none.
- `dcn35_link_encoder_setup()` programs `DIG_BE_MODE` and enables the DIG backend clock.
- `dcn35_link_encoder_set_fgcg()` toggles `DIO_FGCG_REP_DIS`.
- `dcn35_link_enc_funcs` binds DCN35 setup, DIG mode/enabled checks, DP/MST/disable overrides, DCN31 alt-mode/max-cap, DIO mux, and DPIA hooks.
- `dcn35_link_encoder_enable_dpia_output()` and `dcn35_link_encoder_disable_dpia_output()` issue DMUB DPIA commands.

## Control Flow
Construction copies init data, marks USB-C connectors after copying feature support, maps UNIPHY A-E to preferred DIG engines, imports connector speed caps, sets DP2/UHBR capability bits, and applies HDMI debug overrides. DP/MST/disable operations branch on `config.unify_link_enc_assignment`: non-unified mode delegates to DCN31 DPIA-aware paths, while unified mode calls older DIO helpers directly. Explicit DPIA enable builds a DMUB command after `enc1_configure_encoder()`; disable checks whether DIG is enabled before sending a disable command and clearing training complete.

## Dependencies
The file depends on register helpers, DCN31 link encoder helpers, DCN35 header, DMUB service, VBIOS connector speed caps, and inherited DCN1/DCN2 link encoder functions.

## Integration Points
It integrates with display core link assignment policy, DMUB DPIA control, USB-C capability logic, DIO PHY muxing, HPD, FEC, and DP/TMDS/MST output setup.

## Risks
The behavior changes based on `unify_link_enc_assignment`, so both paths need coverage. DIG enabled state only checks the clock bit, unlike DCN401 which also checks an enable bit. DPIA commands assume caller-provided `dpia_id`, `digmode`, and FEC readiness are correct.

## Test/Build Signals
Build signals include missing `link_encoder_funcs` DPIA members or register fields. Runtime signals include DIG mode readback, FGCg toggling, DP/MST enable/disable in unified and non-unified modes, DPIA DMUB command success, and connector speed cap propagation.
