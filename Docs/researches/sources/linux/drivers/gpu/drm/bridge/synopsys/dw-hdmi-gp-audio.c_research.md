# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/dw-hdmi-gp-audio.c

## Purpose
`dw-hdmi-gp-audio.c` exposes the DesignWare HDMI General Purpose Audio interface through the generic `hdmi-codec` platform device. It delegates the actual HDMI audio register programming to parent DW-HDMI helper calls.

## Important APIs/Data Structures
- `struct snd_dw_hdmi` stores copied `dw_hdmi_audio_data`, the registered HDMI codec platform device, and an unused position field.
- `default_hdmi_channel_config[]` maps 2-8 channels to CEA channel allocation and HDMI channel config values.
- `audio_codec_ops` implements HDMI codec `.hw_params`, `.audio_shutdown`, `.mute_stream`, `.get_eld`, and `.hook_plugged_cb`.
- Probe builds `struct hdmi_codec_pdata` with I2S enabled, SPDIF disabled, max 8 channels, and driver data pointing to the parent audio data.

## Control Flow
Probe copies parent platform data into driver state and registers an `HDMI_CODEC_DRV_NAME` platform device. The codec `hw_params` callback programs sample rate, channel count, channel allocation, non-PCM flag, sample width, and IEC958 mode through parent DW-HDMI helper functions. `mute_stream` enables or disables parent HDMI audio based on mute state. `get_eld` copies parent ELD into the codec buffer or returns an empty ELD if unavailable. Remove unregisters the codec platform device.

## Dependencies
The file depends on platform device APIs, HDMI codec ASoC glue, ALSA IEC958 definitions, DRM connector/EDID types, DMA engine headers, and parent DW-HDMI helper functions from `drm/bridge/dw_hdmi.h`.

## Integration Points
The parent DW-HDMI driver creates a platform device named `dw-hdmi-gp-audio` with `dw_hdmi_audio_data`. This module in turn creates the generic HDMI codec child used by ASoC machine drivers. Plug notifications are hooked through `dw_hdmi_set_plugged_cb`.

## Risks
`params->channels - 2` indexes the channel table and assumes the HDMI codec layer constrains channel counts to 2-8. The `conf1` values in the table are defined but not used by this GP path. Shutdown is empty, so disable behavior relies on mute callbacks. ELD absence is reported as zeroed data rather than failure, which may hide connector timing issues from audio users.

## Test/Build Signals
Build signals require `CONFIG_DRM_DW_HDMI_GP_AUDIO`, `SND`, PCM/ELD/IEC958 support, and HDMI codec support. Runtime signals include HDMI codec platform-device registration, ASoC card binding, ELD reads, mute/unmute enabling parent audio, and correct sample/channel programming for PCM and IEC958-subframe formats.
