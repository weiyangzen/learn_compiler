# Research: sources/linux/sound/usb/usx2y/us144mkii_controls.c

## Purpose
This file defines ALSA mixer controls for US-144MKII routing and sample-rate reporting. It exposes selectable sources for analog line outputs, digital outputs, capture channels 1/2, and capture channels 3/4, plus a read-only "Sample Rate" control.

## Important APIs/Data Structures
The main exported API is `tascam_create_controls()`. Static `snd_kcontrol_new` definitions bind ALSA callbacks for each enumerated routing control. The callbacks read and write `line_out_source`, `digital_out_source`, `capture_12_source`, `capture_34_source`, and `current_rate` in `struct tascam_card`.

## Control Flow
Each enum control has an `info` callback returning two choices, a `get` callback that copies the current routing field under `tascam->lock`, and a `put` callback that validates item index 0 or 1, updates the field under the lock, and reports whether the value changed. The sample-rate `get` callback returns cached `current_rate` when set; otherwise it sends a UAC `GET_CUR` control request to the audio input endpoint and reconstructs a 24-bit little-endian rate.

## Dependencies
It depends on ALSA control APIs, USB control messages, constants from `us144mkii.h`, and the shared routing state consumed by PCM playback/capture processing.

## Integration Points
`tascam_probe()` calls `tascam_create_controls()` after PCM and MIDI creation. Playback routing uses the output controls in `process_playback_routing_us144mkii()`, and capture routing uses the input controls in `process_capture_routing_us144mkii()`.

## Risks
Control changes take effect immediately while audio may be active, so routing flips can occur mid-stream. The sample-rate USB read ignores short negative errors unless `err >= 3`, returning zero on failure. The control names are user-visible ABI, so renaming them would affect mixer scripts.

## Test/Build Signals
Build checks are successful `snd_ctl_new1()` usage and callback signatures. Runtime signals are visible controls in `amixer`, valid enum constraints, correct channel routing during playback/capture, and sane "Sample Rate" values before and after `hw_params`.
