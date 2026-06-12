# Research: sources/linux/sound/usb/usx2y/us144mkii.c

## Purpose
This file is the USB driver entry point for the TASCAM US-144 and US-144MKII ALSA driver. It binds matching USB devices, performs the initial vendor handshake, configures both audio and MIDI interfaces to alternate setting 1, creates the ALSA card, PCM, rawmidi, and mixer controls, allocates all URBs and buffers, and tears them down on disconnect, suspend, and card free.

## Important APIs/Data Structures
The central object is `struct tascam_card`, allocated as `snd_card` private data. Public helper APIs implemented here are `tascam_alloc_urbs()`, `tascam_free_urbs()`, and `tascam_stop_work_handler()`. The file also defines module parameters `index`, `id`, and `enable`, a `usb_device_id` table for TASCAM IDs, and the `usb_driver` callbacks.

## Control Flow
`tascam_probe()` ignores interface 1 until interface 0 has created shared driver state, reads a vendor mode byte, sets interface alternates, allocates an ALSA card, initializes locks, anchors, timer, work items, FIFO state, and subdevices, then registers the card. `tascam_alloc_urbs()` prepares playback isochronous URBs, feedback isochronous URBs, capture bulk URBs, MIDI bulk URBs, and capture decode/routing buffers. `tascam_disconnect()` and suspend paths cancel work, kill anchors, and free resources.

## Dependencies
It depends on ALSA core/PCM/rawmidi APIs, Linux USB URB/anchor/control-message APIs, `us144mkii.h`, and callbacks implemented in the playback, capture, MIDI, PCM, and controls files.

## Integration Points
Probe delegates PCM setup to `tascam_init_pcm()`, rawmidi setup to `tascam_create_midi()`, mixer setup to `tascam_create_controls()`, and URB completions to `playback_urb_complete()`, `feedback_urb_complete()`, `capture_urb_complete()`, and MIDI completion handlers.

## Risks
The global `dev_idx` is simple and can be fragile around partial multi-interface probe failures. `active_urbs` accounting is shared with completion paths and can become misleading on early submission failure. The code sets both interfaces from interface-0 probe, so missing or already-bound interface 1 causes probe failure.

## Test/Build Signals
Build coverage requires `snd-us144mkii` objects to link against all declared callbacks. Runtime smoke signals are successful USB probe, ALSA card registration, valid `aplay`/`arecord` open, rawmidi creation, clean suspend/resume, and no URB leaks or workqueue use-after-free reports on disconnect.
