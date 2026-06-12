# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_link_encoder.c

## Purpose
This file specializes the DCN2 link encoder for DCN2.0.1, mainly around USB-C/DP alt-mode capability handling and construction-time feature population.

## Important APIs/Data Structures
Important functions are `dcn201_link_encoder_get_max_link_cap()`, `dcn201_link_encoder_is_in_alt_mode()`, and `dcn201_link_encoder_construct()`. The function table is `dcn201_link_enc_funcs`. It initializes a `struct dcn20_link_encoder` containing a `struct dcn10_link_encoder`.

## Control Flow
Max-link-cap first delegates to DCN10 capability logic, then reads `RDPCSTX_PHY_CNTL2`. On USB-C combo PHY, if alt mode is enabled but not DP4, it caps lane count at two. Alt-mode state reads `RDPCS_PHY_DPALT_DISABLE` and returns the inverse. Construction fills the base link encoder, register tables, preferred DIG engine for UNIPHY A/B, default signal mask, default HDMI 6Gb flag, then overrides capabilities from VBIOS and debug settings.

## Dependencies
The file depends on DCN10/DCN20 link encoder helpers, register helper macros, BIOS capability callbacks, GPIO/HPD data, and stream encoder types.

## Integration Points
Resource construction calls `dcn201_link_encoder_construct()` for DCN201 link encoders. The resulting generic link encoder vtable delegates most operations to DCN10/DCN20 helpers while overriding alt-mode and max-link-cap behavior.

## Risks
Only UNIPHY A and B are accepted; other transmitters assert and become unknown. VBIOS capability failure leaves defaults and logs a warning. USB-C lane limiting depends on correct interpretation of DPALT fields.

## Test/Build Signals
Build requires inherited encoder symbols and DPCS field definitions. Runtime signals include correct DP lane cap on USB-C alt mode, working HPD, DP/HDMI/DVI/eDP enable paths, and VBIOS feature overrides for HBR2/HBR3/HDMI 6Gb.
