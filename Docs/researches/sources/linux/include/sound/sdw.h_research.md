# Research: sources/linux/include/sound/sdw.h

## Purpose
This header provides a small ALSA/ASoC helper for converting PCM hardware parameters into SoundWire stream and port configuration defaults.

## Important APIs and Data Structures
The only API is inline `snd_sdw_params_to_config()`. It fills `struct sdw_stream_config` fields `frame_rate`, `ch_count`, `bps`, and `direction`, and fills `struct sdw_port_config` field `ch_mask`. It consumes `struct snd_pcm_substream` and `struct snd_pcm_hw_params`.

## Control Flow
Callers pass a PCM substream, negotiated hardware parameters, and SoundWire config structures. The helper copies the sample rate and channel count, derives bits-per-sample from the PCM format width, maps playback streams to `SDW_DATA_DIR_RX` and capture streams to `SDW_DATA_DIR_TX`, then creates a contiguous channel mask from channel count.

## Dependencies
The header depends on Linux SoundWire core types, ALSA PCM types, PCM parameter helpers, and `GENMASK()`. It includes `<linux/soundwire/sdw.h>`, `<sound/asound.h>`, `<sound/pcm.h>`, and `<sound/pcm_params.h>`.

## Integration Points
SoundWire ASoC codec and machine drivers can use this as a baseline conversion before overriding port number or board-specific fields. It sits between ALSA PCM parameter negotiation and SoundWire stream setup.

## Risks
The helper only sets basic defaults; callers still must set the port number and any nontrivial SoundWire configuration. `GENMASK(ch_count - 1, 0)` assumes a nonzero channel count. The direction names are SoundWire bus-relative, so misuse with playback/capture assumptions can invert data flow.

## Test and Build Signals
Build signals include SoundWire audio drivers compiling with ALSA PCM helpers. Runtime signals include SoundWire stream setup receiving expected rate, width, channel count, direction, and channel mask for both playback and capture streams.
