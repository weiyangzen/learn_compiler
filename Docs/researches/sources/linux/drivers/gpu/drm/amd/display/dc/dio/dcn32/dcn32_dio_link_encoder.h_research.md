# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_link_encoder.h

## Purpose
Declares the DCN3.2 link encoder constructor and generation-specific helper entry points for hardware init, DP enable, USB-C alt-mode query, and max link capability adjustment.

## Important APIs/Data Structures
- `dcn32_link_encoder_construct()` initializes a `struct dcn20_link_encoder` with DCN32 behavior.
- `enc32_hw_init()` is the hardware initialization hook.
- `dcn32_link_encoder_enable_dp_output()` is the DP SST enable override.
- `dcn32_link_encoder_is_in_alt_mode()` reports USB-C DP-alt state.
- `dcn32_link_encoder_get_max_link_cap()` adjusts lane count based on DP-alt lane sharing.

## Control Flow
There is no executable code in the header. The declared functions are installed into the `link_encoder_funcs` table by the C implementation and called by generic display core link-management paths.

## Dependencies
The header relies on link encoder, DC context, encoder init, feature support, register table, and link settings types brought in by surrounding includes in C users.

## Integration Points
DCN321 and DCN401 reuse DCN32 helpers for hardware init or USB-C capability handling. Resource creation uses the constructor to attach register tables and feature flags to the runtime link encoder object.

## Risks
Because this header only exposes a minimal set of prototypes, derived files must include the correct base headers for shared helpers. Signature drift in the link encoder interface would surface here and in all users.

## Test/Build Signals
Build signals are prototype and function pointer compatibility. Runtime signals include successful DCN32 constructor use, AUX/TMDS initialization, DP enable, USB-C alt-mode detection, and lane-cap adjustment.
