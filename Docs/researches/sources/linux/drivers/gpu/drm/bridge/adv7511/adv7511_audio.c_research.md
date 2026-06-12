# Research: sources/linux/drivers/gpu/drm/bridge/adv7511/adv7511_audio.c

## Purpose
`adv7511_audio.c` implements the optional HDMI audio bridge callbacks for ADV7511-family transmitters, configuring I2S/SPDIF input, N/CTS values, sample metadata, packet enables, and audio infoframes.

## Important APIs/Data Structures
Public callbacks are `adv7511_hdmi_audio_prepare()`, `adv7511_hdmi_audio_startup()`, and `adv7511_hdmi_audio_shutdown()`. Internal helpers include `adv7511_calc_cts_n()` and `adv7511_update_cts_n()`. The code uses `hdmi_codec_daifmt`, `hdmi_codec_params`, and fields in `struct adv7511`.

## Control Flow
Prepare validates sample rate, sample width, and audio format, maps them to ADV7511 register encodings, updates audio source/config/I2S registers, stores `f_audio`, calculates and writes N/CTS, updates sample-length/frequency fields, then asks DRM HDMI helpers to update the audio infoframe. Startup unmutes/enables audio packet paths and SPDIF receiver when selected. Shutdown disables SPDIF if needed and clears the audio infoframe.

## Dependencies
It depends on ALSA SoC/PCM headers, HDMI codec types, OF graph include, DRM HDMI state helpers, and `adv7511.h`.

## Integration Points
`adv7511_drv.c` installs these callbacks in `drm_bridge_funcs` when audio Kconfig is enabled. The functions rely on `adv7511->f_tmds` being set by video mode programming.

## Risks
Unsupported sample rates or widths return `-EINVAL`. Incorrect `f_tmds` or `f_audio` produces bad N/CTS values and audio dropouts. SPDIF enable state must match selected source.

## Test/Build Signals
Build with `CONFIG_DRM_I2C_ADV7511_AUDIO=y`. Runtime signals include HDMI codec device exposure, successful playback for supported rates/widths, correct audio infoframes, and no audio packets after shutdown.
