# Research: sources/linux/drivers/usb/gadget/function/u_uac1_legacy.c

## Purpose
This file implements legacy UAC1 ALSA passthrough helpers that open existing ALSA PCM/control device files and write USB audio playback data into the kernel ALSA PCM substream.

## Important APIs and Data Structures
The exported helpers are `gaudio_setup()`, `gaudio_cleanup()`, `u_audio_playback()`, `u_audio_get_playback_channels()`, and `u_audio_get_playback_rate()`. It operates on `struct gaudio` and `struct gaudio_snd_dev` from `u_uac1_legacy.h`. Internal helpers refine ALSA hardware parameters and configure playback defaults.

## Control Flow
`gaudio_setup()` calls `gaudio_open_snd_dev()`, which reads file paths from `f_uac1_legacy_opts`, opens the control device, opens the playback PCM file, extracts its substream, applies default 48 kHz stereo S16 interleaved hardware parameters, and optionally opens the capture PCM file. `u_audio_playback()` checks for XRUN or suspend states, prepares the PCM if needed, converts byte count to frames, writes to the kernel PCM substream, and retries on short/error writes. `gaudio_cleanup()` closes any opened control, playback, and capture files.

## Dependencies
The file depends on kernel file APIs, ALSA PCM internals and kernel ioctls, USB gadget logging macros through `struct gaudio`, and option state from `u_uac1_legacy.h`.

## Integration Points
Legacy UAC1 function code uses this helper instead of the newer virtual ALSA-card utility. The USB side receives audio packets and calls `u_audio_playback()` to forward data to pre-existing ALSA device nodes.

## Risks
File paths default to `/dev/snd/...` and must exist in the kernel namespace. Error handling opens control then playback and may return early without closing already opened files on intermediate failure unless cleanup follows. `u_audio_playback()` retries indefinitely on persistent nonmatching frame writes unless prepare/write eventually succeeds. Capture open failure is tolerated but leaves capture fields empty.

## Test and Build Signals
Build coverage requires ALSA PCM internals and legacy UAC1 support. Runtime signals include successful opening of configured ALSA device files, hardware params set to 48 kHz stereo S16 by default, playback data reaching the target PCM, XRUN recovery, and file closure during cleanup.
