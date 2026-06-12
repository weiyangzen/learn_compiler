# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/dw-hdmi-i2s-audio.c

## Purpose
`dw-hdmi-i2s-audio.c` exposes the DesignWare HDMI I2S audio interface as a generic HDMI codec platform device for ASoC. It programs the parent DW-HDMI audio registers through callbacks supplied in `dw_hdmi_i2s_audio_data`.

## Important APIs/Data Structures
- `struct dw_hdmi_i2s_audio_data` supplies parent HDMI pointer, byte register `write`/`read` callbacks, and an ELD callback.
- `dw_hdmi_i2s_ops` implements HDMI codec `.hw_params`, `.audio_startup`, `.audio_shutdown`, `.get_eld`, `.get_dai_id`, and `.hook_plugged_cb`.
- `snd_dw_hdmi_probe()` creates a generic `HDMI_CODEC_DRV_NAME` platform device with I2S enabled and max 8 channels.

## Control Flow
`hw_params` rejects clock-provider configurations where the codec would provide bit or frame clocks, resets I2S FIFOs, selects 64fs input clocking, enables the number of I2S lanes required for the channel count, encodes sample width and data format, updates parent HDMI sample rate/channel status/channel count/channel allocation, and writes the audio config registers. Startup enables parent HDMI audio; shutdown disables it. `get_eld` copies parent ELD or returns an empty buffer. `get_dai_id` maps OF graph port 2 to sound port 0. Probe registers the generic HDMI codec platform device, and remove unregisters it.

## Dependencies
The module depends on platform-device registration, DMA mask setup, DRM DW-HDMI helper APIs, OF graph endpoint parsing, ALSA/ASoC HDMI codec interfaces, and register definitions from `dw-hdmi.h`.

## Integration Points
The parent DW-HDMI core provides platform data and register callbacks. ASoC machine drivers bind to the generated HDMI codec device. Device tree audio graph integration expects the HDMI sound endpoint on port 2.

## Risks
Unsupported audio formats or clock-provider configurations fail `hw_params`. Sample widths other than 16, 24, or 32 leave `conf1` width bits unset unless rejected elsewhere. Channel table behavior is implicit through lane enables rather than explicit channel allocation mapping, which comes from `hparms->cea.channel_allocation`. The codec child is manually registered and must be unregistered on remove to avoid stale devices.

## Test/Build Signals
Build signals require `CONFIG_DRM_DW_HDMI_I2S_AUDIO`, `SND_SOC`, and `SND_SOC_HDMI_CODEC`. Runtime signals include HDMI codec registration, ASoC DAI endpoint matching on port 2, successful hw_params for I2S/right-justified/left-justified/DSP modes, ELD propagation, and audio enable/disable around stream startup/shutdown.
