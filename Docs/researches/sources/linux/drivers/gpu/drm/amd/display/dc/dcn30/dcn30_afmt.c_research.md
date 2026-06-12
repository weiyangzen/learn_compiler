# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_afmt.c

## Purpose
This file implements the DCN3 audio formatter control path for HDMI and DisplayPort audio packet setup, audio source mapping, mute/power behavior, and immediate audio infoframe update.

## Important APIs/Data Structures
Public functions are `afmt3_setup_hdmi_audio()`, `afmt3_se_audio_setup()`, `afmt3_audio_mute_control()`, `afmt3_audio_info_immediate_update()`, `afmt3_setup_dp_audio()`, and `afmt3_construct()`. The local `speakers_to_channels()` maps `struct audio_speaker_flags` into `union audio_cea_channels`. The function table is `dcn30_afmt_funcs`.

## Control Flow
HDMI setup powers on if a power callback exists, enables 60958 channel-status update, clears audio layout and OSF overrides, and programs channel numbers. Stream encoder audio setup validates `audio_info`, maps speaker flags to channel allocation, selects the AZ audio instance, enables channels, and clears forced memory power-off when no power callback exists. Mute toggles optional power callbacks and controls sample send. DP setup powers on and programs 60958/infoframe update fields. Construction binds context, instance, vtable, and register metadata.

## Dependencies
The file depends on BIOS/audio shared types, `hw_shared.h`, `dcn30_afmt.h`, `reg_helper`, and optional AFMT power callbacks supplied through the function table.

## Integration Points
Stream encoder and audio setup paths call the generic `afmt` functions to configure audio packets for HDMI or DP. Resource construction creates `dcn30_afmt` instances with register tables.

## Risks
`afmt3_se_audio_setup()` asserts on null `audio_info` but still returns gracefully to avoid a crash. Speaker mapping has exclusivity assumptions for rear/front center combinations. Power callback absence changes memory power handling.

## Test/Build Signals
Build requires AFMT register fields and audio type definitions. Runtime validation should cover HDMI and DP audio, channel allocation for multiple speaker layouts, mute/unmute power transitions, and immediate infoframe update.
