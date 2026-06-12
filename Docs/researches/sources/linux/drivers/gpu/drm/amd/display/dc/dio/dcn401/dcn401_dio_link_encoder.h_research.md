# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_link_encoder.h

## Purpose
Declares DCN4.01 link encoder masks and public helper prototypes. It exposes backend clock/mode, backend enable, FEC, AUX, DIO link mux, and DP stream/training fields required by the C implementation.

## Important APIs/Data Structures
- `LINK_ENCODER_MASK_SH_LIST_DCN401(mask_sh)` lists fields for `DIG_BE_CLK_CNTL`, `DIG_BE_EN_CNTL`, FEC status/control, TMDS, AUX timing, DIO link encoder selection, DP stream control/status, and DP training complete.
- `dcn401_link_encoder_construct()` creates the DCN401 link encoder object.
- `enc401_hw_init()` initializes AUX/TMDS hardware state.
- `dcn401_link_encoder_enable_dp_output()`, `dcn401_link_encoder_setup()`, `dcn401_get_dig_mode()`, and `dcn401_is_dig_enabled()` are the generation-specific callbacks.

## Control Flow
This header only declares macros and prototypes. Runtime flow is supplied by `dcn401_dio_link_encoder.c`, which installs these helpers into `struct link_encoder_funcs`.

## Dependencies
It relies on display core link encoder, signal, link settings, encoder init, feature support, and DCN10 register table types. The implementation also uses DCN31/DCN32 helper declarations.

## Integration Points
The mask list is consumed by DCN401 resource table generation. The prototypes integrate DCN401 behavior with generic display link management and derived helper reuse.

## Risks
The header declares `dcn401_get_dig_mode()` twice, once as a multi-line prototype and once as a single-line prototype. The duplicate declarations are compatible but should remain identical. Incorrect backend enable masks would directly affect `is_dig_enabled()` and output disable/enable state tracking.

## Test/Build Signals
Compile-time signals include duplicate prototype incompatibility, missing fields, or function pointer signature drift. Runtime signals include DIG backend enable/mode readback, DP/TMDS/MST setup, AUX initialization, FEC status, and USB-C alt-mode capability behavior through reused DCN32 helpers.
