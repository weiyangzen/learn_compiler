# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_link_encoder.c

## Purpose
This file implements the DCN42 DIO link encoder constructor and DCN42 HPD-specific helpers. It mainly composes existing DCN35/DCN401 link encoder operations into a DCN42 `link_encoder_funcs` table while adding HPD sense and HPD filter programming through DCN42 register fields.

## Important APIs/data structures
- `dcn42_get_hpd_state()` reads `DC_HPD_INT_STATUS.DC_HPD_SENSE` and returns the hotplug-detect sense state.
- `dcn42_program_hpd_filter()` writes connect and disconnect debounce delays to `DC_HPD_TOGGLE_FILT_CNTL`.
- `dcn42_link_encoder_construct()` initializes `struct dcn20_link_encoder`/`struct dcn10_link_encoder`, assigns functions, connector metadata, feature flags, output signal mask, register tables, and preferred DIG engine.
- Static `dcn42_link_enc_funcs` maps the generic link encoder interface to DCN35, DCN32, DCN31, DCN10, DCN401, and local DCN42 operations.

## Control flow
The constructor copies initialization data into the base encoder, marks USB-C connectors as DP-over-USB-C, initializes supported signal types, stores register/shift/mask tables, maps UNIPHY transmitters A-E to DIGA-DIGE preferred engines, then queries VBIOS connector speed capabilities. If the VBIOS query succeeds, it updates HBR/UHBR/HDMI capability flags and marks DP2 capable; otherwise it logs a warning. A debug flag can force HDMI 6 Gb/s support off.

## Dependencies
The file includes `reg_helper.h`, core and link encoder interfaces, DCN35 link encoder declarations, and the DCN42 header. It depends on HPD register access wrappers defined locally over `generic_reg_get` and `generic_reg_set_ex`, and on VBIOS callbacks through `init_data->ctx->dc_bios->funcs`.

## Integration points
It integrates with BIOS capability discovery through `get_connector_speed_cap_info`, with hotplug management through the `.get_hpd_state` and `.program_hpd_filter` function pointers, and with the broader encoder stack through inherited function pointers such as DP output enable, MST allocation update, FEC control, DIG frontend queries, and DPIA output control.

## Risks
The constructor assumes transmitter-to-DIG mapping only for UNIPHY A-E and asserts on other transmitters. DP2/UHBR flags depend on VBIOS data and are forced into the generic feature bitset, so bad firmware data can affect link training choices. HPD filter values are passed through directly, making unit conversion and valid-range ownership important at call sites.

## Test/build signals
Build signals include successful resolution of all inherited function names in `dcn42_link_enc_funcs` and DCN42 link encoder register fields. Runtime signals include correct HPD sense reporting, stable connect/disconnect debounce behavior, correct feature flags for HBR2/HBR3/UHBR/HDMI from VBIOS, and successful DP/HDMI enable paths that reuse the inherited function table.
