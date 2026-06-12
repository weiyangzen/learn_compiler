# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/audio.h

## Purpose
`audio.h` defines the display audio hardware abstraction for DC. It covers endpoint validation, Azalia hardware enable/disable, audio stream configuration, high-bit-rate audio disable, wall-clock DTO setup, initialization, and destruction.

## Important APIs/data structures
`struct audio_funcs` declares `endpoint_valid`, `hw_init`, `az_enable`, `az_disable`, `az_configure`, `az_disable_hbr_audio`, `wall_dto_setup`, and `destroy`. `az_configure` consumes signal type, CRTC audio timing information, audio capabilities/info, and DP link audio information. `wall_dto_setup` consumes signal, CRTC info, and audio PLL info.

`struct audio` stores the function table, DC context, hardware instance, and enabled state.

## Control flow
The normal flow validates an endpoint, initializes audio hardware, enables Azalia audio, configures stream-specific audio parameters from timing/link info, programs wall-clock DTO, and disables or destroys the endpoint during teardown. HBR audio can be explicitly disabled when required.

## Dependencies
The header includes `audio_types.h`, which supplies `audio_crtc_info`, `audio_info`, `audio_dp_link_info`, `audio_pll_info`, and signal-related definitions.

## Integration points
`resource_pool` owns audio instances, `stream_resource` references the audio object assigned to a stream, and HWSS exposes enable/disable audio stream callbacks that use this abstraction.

## Risks
Audio timing depends on exact CRTC/link/PLL data. Mismatched signal type or stale DP link info can lead to silent audio or clock drift. The enabled flag must track hardware state across modesets and suspend/resume.

## Test/build signals
Build signals are implementation vtables for display audio blocks. Runtime signals include HDMI/DP audio enumeration, stable playback across modesets, correct HBR handling, and no regressions on stream disable/re-enable.
