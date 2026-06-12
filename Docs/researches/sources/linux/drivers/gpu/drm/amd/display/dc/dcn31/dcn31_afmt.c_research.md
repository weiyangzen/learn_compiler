# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_afmt.c

## Purpose
This file defines the DCN31 AFMT wrapper. It reuses DCN30 AFMT audio setup operations and adds AFMT memory low-power control callbacks.

## Important APIs/Data Structures
`afmt31_construct` initializes `struct dcn31_afmt`. `afmt31_powerdown` and `afmt31_poweron` are exposed through `struct afmt_funcs`. The function table also points to inherited helpers `afmt3_setup_hdmi_audio`, `afmt3_se_audio_setup`, `afmt3_audio_mute_control`, `afmt3_audio_info_immediate_update`, and `afmt3_setup_dp_audio`.

## Control Flow
Powerdown exits immediately if `dc->debug.enable_mem_low_power.bits.afmt` is false; otherwise it clears `AFMT_MEM_PWR_DIS` and forces memory low power. Poweron follows the same debug gate and then sets `AFMT_MEM_PWR_DIS` while clearing the force bit. Construction assigns base context, instance id, function table, and register metadata.

## Dependencies
The file includes DC BIOS and shared hardware headers, `dcn30/dcn30_afmt.h` for inherited AFMT behavior, `dcn31_afmt.h` for the concrete type, `reg_helper.h`, and `dc/dc.h` for debug flags.

## Integration Points
Stream encoder audio code can call AFMT operations through `enc->afmt->funcs`. DCN31 resource construction uses `afmt31_construct` to bind register tables to the generic AFMT interface.

## Risks
The low-power paths are controlled by debug configuration and do not check `AFMT_MEM_PWR_STATE` after writes. Incorrect debug gating or register mapping can leave AFMT memory forced off while audio paths expect it to operate.

## Test/Build Signals
Build requires DCN30 AFMT symbols and DCN31 memory-power fields. Runtime signals include normal HDMI/DP audio setup through inherited callbacks and correct AFMT memory-power transitions when the debug low-power bit is enabled.
