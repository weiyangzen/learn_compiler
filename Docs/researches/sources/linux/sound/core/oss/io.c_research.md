# Research: sources/linux/sound/core/oss/io.c

## Purpose
This file implements the terminal I/O plugin for OSS PCM emulation. It bridges the plugin chain to actual OSS read/write functions for playback and capture.

## Important APIs/Data Structures
The main builder is `snd_pcm_plugin_build_io()`. Transfer callbacks are `io_playback_transfer()` and `io_capture_transfer()`. `io_src_channels()` marks interleaved playback source channels wanted. The plugin's `extra_data` stores a per-channel pointer array for noninterleaved access.

## Control Flow
The builder derives a plugin format from PCM hardware params, allocates an identity-format plugin, stores the negotiated access mode, and selects playback or capture transfer. Interleaved playback writes from `src_channels->area.addr`; noninterleaved playback builds a channel pointer vector and calls `snd_pcm_oss_writev3()`. Capture mirrors this with read/readv into destination channels.

## Dependencies
It depends on OSS PCM read/write helpers, ALSA PCM params accessors, plugin allocation, and `pcm_plugin.h`.

## Integration Points
This is the end of the OSS PCM plugin graph, connecting converted plugin buffers to the real substream I/O path. It is included only when OSS PCM plugin support is built.

## Risks
Noninterleaved paths rely on `extra_data` being large enough for all channel pointers. Disabled channels are passed as NULL to vector I/O. Interleaved playback's client-channel setup must mark all channels wanted so upstream plugins fill the buffer.

## Test/Build Signals
Runtime signals include successful OSS interleaved and noninterleaved playback/capture, correct channel enable handling, and no underrun from missing wanted-channel markings.
