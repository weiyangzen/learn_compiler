# Research: sources/linux/include/sound/pcm_iec958.h

## Purpose
This header declares helpers for creating and filling IEC958/S/PDIF consumer channel-status bytes from PCM runtime or hardware-parameter data.

## Important APIs/Data Structures
The APIs are `snd_pcm_create_iec958_consumer_default`, `snd_pcm_fill_iec958_consumer`, `snd_pcm_fill_iec958_consumer_hw_params`, `snd_pcm_create_iec958_consumer`, and `snd_pcm_create_iec958_consumer_hw_params`. They operate on caller-provided `u8` channel-status buffers and either `struct snd_pcm_runtime` or `struct snd_pcm_hw_params`.

## Control Flow
Drivers or HDMI/SPDIF helpers allocate a channel-status buffer, fill defaults or derive status from negotiated runtime/hw_params, and pass the resulting bytes to the hardware or infoframe layer.

## Dependencies
The header includes Linux fixed-width types. PCM runtime and hw_params structures are referenced by pointer and supplied by includers.

## Integration Points
SPDIF, HDMI, and IEC958-capable PCM drivers use these helpers to keep channel-status generation consistent with ALSA format and sample-rate negotiation.

## Risks
The caller must pass a buffer length large enough for the channel-status data. Runtime-derived status must match the final negotiated PCM parameters, or receivers may interpret the stream incorrectly.

## Test/Build Signals
Build signals are IEC958 helper users compiling. Runtime signals include correct S/PDIF or HDMI receiver sample-rate detection, sane channel-status defaults, and no buffer-length failures.
