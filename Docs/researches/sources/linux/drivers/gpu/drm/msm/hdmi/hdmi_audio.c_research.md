# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi_audio.c

## Purpose

This file implements HDMI audio register programming and DRM bridge HDMI-audio callbacks for the MSM HDMI block. It validates supported sample rates, updates audio infoframes through DRM helpers, computes ACR N/CTS values, and enables or disables HDMI audio packets based on video power state.

## Important APIs/Data Structures

- `msm_hdmi_audio_update()` is the central register update path for ACR packets, VBI/general-control packets, audio sample packets, interrupt enables, and audio engine control.
- `msm_hdmi_bridge_audio_prepare()` is the DRM bridge HDMI-audio prepare callback; it validates sample rate, updates the connector audio infoframe, records audio state, and calls `msm_hdmi_audio_update()`.
- `msm_hdmi_bridge_audio_shutdown()` clears the connector audio infoframe, resets audio state to disabled stereo defaults, and updates hardware.
- `struct hdmi_audio` in `hdmi.h` stores `enabled`, `rate`, and `channels`.

## Control Flow

Prepare accepts only 32 kHz, 44.1/48 kHz, 88.2/96 kHz, and 176.4/192 kHz rates. It asks DRM atomic HDMI helpers to update the audio infoframe, stores rate/channels, marks audio enabled, and programs hardware. The update path refuses non-HDMI sinks, disables audio if video is not powered or no pixel clock is set, reads current packet/control registers, clears ACR selection bits, and either programs N/CTS/multiplier/select fields plus packet enables or clears packet/audio-engine enables. Shutdown clears the infoframe and disables hardware through the same update function.

## Dependencies

The file depends on DRM HDMI helper/state helper APIs, Linux HDMI definitions, ALSA `hdmi-codec` bridge types, generated HDMI register macros via `hdmi.h`, and `drm_hdmi_acr_get_n_cts()` for ACR values.

## Integration Points

`hdmi_bridge.c` exposes these callbacks through `drm_bridge_funcs` with `DRM_BRIDGE_OP_HDMI_AUDIO`. The bridge pre-enable path also calls `msm_hdmi_audio_update()` after video state changes so pending audio state can be applied once pixel clock and power are valid. Connector HDMI infoframe state is maintained by DRM helper calls.

## Risks

Audio update returns `-EINVAL` for DVI sinks; callers must tolerate that when display info is not HDMI. Audio can be requested before video is powered, in which case state remains enabled but hardware packets are suppressed until a later update. Only a fixed set of sample rates is accepted. Register updates are not explicitly locked here, so sequencing relies on bridge/audio callback ordering and HDMI power state.

## Test/Build Signals

Build coverage requires HDMI codec and DRM HDMI helper definitions. Runtime validation includes audio prepare/shutdown through the bridge, correct infoframe updates, ACR N/CTS programming at each supported rate, channel layout bit behavior for stereo versus multichannel audio, no audio packets for DVI sinks or powered-off video, and no FIFO underrun/sample-drop interrupts during playback.
