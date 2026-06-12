# Research: sources/linux/sound/usb/usx2y/us144mkii_pcm.c

## Purpose
This file provides common PCM capabilities, hardware-parameter handling, sample-rate device configuration, routing transforms, and shared trigger logic for US-144MKII playback and capture streams.

## Important APIs/Data Structures
It exports `tascam_pcm_hw`, `process_playback_routing_us144mkii()`, `process_capture_routing_us144mkii()`, `us144mkii_configure_device_for_rate()`, `tascam_pcm_hw_params()`, `tascam_pcm_hw_free()`, `tascam_pcm_trigger()`, and `tascam_init_pcm()`. The feedback pattern observer inside `struct tascam_card` is initialized here for playback rates.

## Control Flow
`tascam_pcm_hw_params()` configures feedback frame patterns for playback, then sends the vendor/UAC sample-rate sequence when the requested rate differs from `current_rate`. Routing helpers copy channel pairs between ALSA and device layouts according to mixer control fields. `tascam_pcm_trigger()` starts playback, feedback, and capture URBs together on START/RESUME and schedules stop work on STOP/SUSPEND/PAUSE. `tascam_init_pcm()` installs playback/capture ops and managed buffers.

## Dependencies
It depends on ALSA PCM hardware APIs, USB control messages, constants from `us144mkii.h`, playback/capture completion callbacks, and anchors/URBs allocated by the main file.

## Integration Points
Playback and capture ops both use this file for `hw_params`, `hw_free`, and `trigger`. Controls mutate routing fields consumed here. Resume reuses `us144mkii_configure_device_for_rate()`.

## Risks
The start path increments `active_urbs` after submit but decrements on failed submit before an increment in some branches, making accounting suspect. The trigger starts capture when playback starts, coupling stream lifetimes. Device configuration relies on undocumented register writes and fixed payload sequences. Playback pattern generation assumes rate divided by 1000 maps to feedback units.

## Test/Build Signals
Build coverage requires all externs in `us144mkii_pcm.h` to resolve. Runtime validation should exercise every supported rate, simultaneous playback/capture start/stop, pause/resume, routing changes, and failure injection around URB submission and control messages.
