# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn35/dcn35_dio_link_encoder.h

## Purpose
Declares the DCN3.5 link encoder mask list and public helper interface. The header exposes backend clock/mode, enable, FEC, AUX, DIO mux, and DPIA-related fields and functions.

## Important APIs/Data Structures
- `LINK_ENCODER_MASK_SH_LIST_DCN35(mask_sh)` lists DCN35 fields for `DIG_BE_CLK_CNTL`, `DIG_BE_EN_CNTL`, FEC, TMDS, AUX timing, DIO link mux, HPD select, DP stream enable/status, and DP training complete.
- `dcn35_link_encoder_construct()` initializes the DCN35 link encoder.
- `dcn35_link_encoder_init()` wraps hardware init.
- `dcn35_link_encoder_set_fgcg()`, `dcn35_is_dig_enabled()`, `dcn35_get_dig_mode()`, and `dcn35_link_encoder_setup()` expose DCN35 backend state/control.
- DP, MST, disable, DPIA enable, and DPIA disable prototypes provide output control.

## Control Flow
This header has no executable flow. It supports compile-time table generation and lets resource/link management code call the C implementation's DCN35-specific hooks.

## Dependencies
It builds on DCN31/DCN30-era link encoder definitions through implementation includes and requires display core link encoder, signal, link settings, and register table types.

## Integration Points
The mask list is consumed by DCN35 resource tables. The helper prototypes integrate with generic link encoder callbacks and optional DPIA paths used by USB4/DP tunneling scenarios.

## Risks
Mask entries must match DCN35 register layout, especially the split between clock control and enable control. DPIA helper prototypes accept raw IDs and mode values, so caller-side validation is important.

## Test/Build Signals
Build signals include field-name mismatches and function pointer signature mismatches. Runtime signals include DIG mode/enable readback, DIO mux setup, DP/MST/TMDS output, DPIA command operation, FEC status, and AUX/HPD handling.
