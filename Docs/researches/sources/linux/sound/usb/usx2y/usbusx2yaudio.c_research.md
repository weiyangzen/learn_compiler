# Research: sources/linux/sound/usb/usx2y/usbusx2yaudio.c

## Purpose
This file implements the standard ALSA PCM audio path for legacy US-X2Y devices. It manages isochronous capture and playback URBs, synchronizes playback packet sizes to capture packet lengths, enforces shared rate/format, configures device rate/format, and creates ALSA PCM devices.

## Important APIs/Data Structures
The exported API is `usx2y_audio_create()`. Important internal helpers include URB retire/prepare/submit functions, state-machine completion handlers, `usx2y_rate_set()`, `usx2y_format_set()`, PCM ops, and substream allocation/free helpers. `snd_usx2y_substream` carries per-stream URBs and pointers.

## Control Flow
Capture URB completion is the synchronization source. When capture and eligible playback URBs have completed, `usx2y_usbframe_complete()` retires old playback/capture data, prepares the next playback URB using capture packet lengths, submits playback and capture URBs for future frames, and advances wait-frame state. PCM prepare sets format/rate if needed, starts capture first, then starts playback. Trigger moves streams between PREPARED and PRERUNNING/RUNNING states.

## Dependencies
It depends on ALSA PCM APIs, Linux USB isochronous APIs, module parameter `nrpacks`, legacy headers, and pipe-4 rate-setting support from `usbusx2y.c`.

## Integration Points
`usX2Yhwdep.c` calls `usx2y_audio_create()` after firmware load. `usx2yhwdeppcm.c` includes this file directly to reuse internal static helpers for the mmap PCM path. MIDI input is paused during format switching.

## Risks
Direct inclusion by another C file is unusual and can hide symbol coupling. Playback requires capture preparedness, so simplex playback still depends on capture sync. Rate-setting uses fixed reverse-engineered endpoint-4 command sequences. Packet counts outside 43-50 frames are treated as fatal.

## Test/Build Signals
Build signals include successful compilation both as a normal object and when included by `usx2yhwdeppcm.c`. Runtime tests should cover S16/S24, 44.1/48 kHz, duplex and capture-only flows, US-428 second capture stream, xruns, and format switching with MIDI active.
