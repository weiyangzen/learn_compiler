# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_audio.c

## Purpose
`dp_audio.c` implements DisplayPort audio register programming for MSM DP. It configures SDP packets, audio clock recovery, safe-to-exit mainlink levels, and audio enable/disable around HDMI-codec prepare and shutdown callbacks.

## Important APIs/Data Structures
The private `struct msm_dp_audio_private` stores platform device, DRM device pointer, link register base, channel count, and embedded public `struct msm_dp_audio`. Public functions are `msm_dp_audio_prepare()`, `msm_dp_audio_shutdown()`, `msm_dp_audio_get()`, and `msm_dp_audio_put()`. Local helpers program stream, timestamp, infoframe, copy-management, and ISRC SDPs, ACR, safe-to-exit level, and `MMSS_DP_AUDIO_CFG`.

## Control Flow
Prepare verifies the DP display is powered on, resolves private audio state from `msm_dp_display->msm_dp_audio`, records the requested channel count, configures all audio SDP headers and SDP enable bits, programs ACR based on current link bandwidth code, sets safe-to-exit level from lane count, enables audio, signals display audio start, and marks audio enabled. Shutdown resolves private state, exits early if audio was never enabled, disables audio, and signals audio completion so display clocks can shut down safely. Allocation is devm-managed but also provides an explicit `put()` wrapper.

## Dependencies
The file depends on Linux platform devices, DRM DP helper constants, DRM EDID/audio integration, HDMI codec structures, DP display/bridge types, DP panel/register definitions, and `msm_dp_utils_pack_sdp_header()`.

## Integration Points
HDMI-codec bridge callbacks call prepare/shutdown. The DP display object supplies power/audio state and receives audio start/complete notifications. Link parameters stored in `struct msm_dp_audio` are expected to be set by DP link/stream setup before audio prepare.

## Risks
Unclocked register access is explicitly guarded by checking `power_on` and `audio_enabled`; incorrect display state propagation can still race audio callbacks. ACR selection defaults to RBR on unknown bandwidth. `drm_dev` in the private structure is declared but not initialized in this file, so debug logging through it may be null unless set elsewhere. SDP constants are low-level and require hardware-specific correctness.

## Test/Build Signals
Runtime signals include successful audio start only when DP is powered, correct shutdown without unclocked access after disconnect, and audible playback across 1/2/4 lanes and supported link rates. Build coverage requires sound HDMI codec headers and DP register definitions.
