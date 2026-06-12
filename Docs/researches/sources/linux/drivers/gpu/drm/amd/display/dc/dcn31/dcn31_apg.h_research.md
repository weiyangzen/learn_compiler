# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_apg.h

## Purpose
This header defines the DCN31 APG hardware wrapper and a small generic APG interface.

## Important APIs/Data Structures
`APG_DCN31_REG_LIST` lists `APG_CONTROL`, `APG_CONTROL2`, `APG_MEM_PWR`, and `APG_DBG_GEN_CONTROL`. `struct dcn31_apg_registers`, `struct dcn31_apg_shift`, and `struct dcn31_apg_mask` carry register metadata. The header also declares `struct apg`, `struct apg_funcs`, and concrete `struct dcn31_apg`.

## Control Flow
There is no executable control flow. Macro expansion provides register and field definitions, while the function pointer table shape determines available APG operations.

## Dependencies
The header expects common kernel macros such as `container_of` and AMD register macros such as `SRI` and `SE_SF`. It references `struct dc_context` and `struct audio_info` from broader display headers.

## Integration Points
`apg31_construct` binds a concrete DCN31 APG to the generic APG callback table. The generic `struct apg_funcs` provides hooks for audio setup and APG enable/disable sequencing.

## Risks
The include guard name says `AGP` rather than `APG`, which is harmless for compilation but can confuse searches. `setup_hdmi_audio` exists in the generic function table but DCN31 construction does not assign it.

## Test/Build Signals
Compile checks should catch missing register fields. Runtime validation should verify reset, enable, disable, and DP audio channel setup on an APG-capable DCN31 target.
