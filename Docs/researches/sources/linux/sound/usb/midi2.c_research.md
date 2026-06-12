# Research: sources/linux/sound/usb/midi2.c

## Purpose
`midi2.c` implements optional USB MIDI 2.0 support for the ALSA USB audio driver. It detects MIDI 2.0 alternate settings, creates ALSA UMP endpoints, pairs USB input/output endpoints by Group Terminal Block IDs, manages UMP URBs, parses USB Group Terminal Block descriptors, optionally probes UMP 1.1 endpoint details, attaches legacy rawmidi views, and falls back to MIDI 1.0 when MIDI 2.0 is disabled or unavailable.

## Important APIs/Data Structures
- Module parameters `midi2_enable` and `midi2_ump_probe` control MIDI 2.0 use and UMP endpoint probing.
- `snd_usb_midi_v2_create()` is the constructor and fallback decision point.
- `snd_usb_midi_v2_suspend_all()`, `snd_usb_midi_v2_resume_all()`, `snd_usb_midi_v2_disconnect_all()`, and `snd_usb_midi_v2_free_all()` are exported lifecycle functions.
- `struct snd_usb_midi2_interface` owns one MIDI 2.0 USB interface, endpoint list, UMP rawmidi list, host interface, and GTB descriptors.
- `struct snd_usb_midi2_endpoint` owns one USB MIDI endpoint, URB array, direction, pipe, packet size, UMP assignment, running/suspended state, lock, and waitqueue.
- `struct snd_usb_midi2_ump` represents one ALSA UMP endpoint backed by one or two USB MIDI endpoints.
- `snd_usb_midi_v2_ump_ops` implements UMP open, close, trigger, and drain callbacks.

## Control Flow
Creation first checks policy and descriptors. It falls back to `__snd_usbmidi_create()` when MIDI 2.0 is disabled, a non-standard quirk is present, there is no MIDI 2.0 alternate setting, or the alternate setting has no endpoints. Otherwise it allocates a MIDI 2.0 interface object, switches to altsetting 1, parses MIDI 2.0 endpoint descriptors, pairs input and output endpoints that share Group Terminal Block IDs, creates unidirectional UMP endpoints for remaining blocks, fetches and parses GTB descriptors, starts input URBs, optionally probes UMP endpoint metadata over the live stream, creates static blocks from GTB descriptors when needed, fills fallback names, and attaches legacy rawmidi devices if configured.

Input URBs are allocated for all input endpoints at setup and submitted continuously. Completion aligns the length to 32-bit UMP words, converts little-endian words to CPU order, calls `snd_ump_receive()`, marks the URB free, and resubmits. Output URBs are allocated on UMP open, filled from `snd_ump_transmit()`, converted to little-endian words, submitted while output is running, drained on close, and freed.

Suspend kills URBs while preserving running state. Resume restores the interface alternate setting, restores running state, and resubmits input or active output. Disconnect marks endpoints disconnected, kills URBs, and drains queues. Free removes endpoints, UMP objects, GTB data, and the interface list entry.

## Dependencies
- ALSA UMP core: `snd_ump_endpoint_new()`, `snd_ump_receive()`, `snd_ump_transmit()`, `snd_ump_parse_endpoint()`, UMP block helpers, and optional legacy rawmidi attachment.
- USB MIDI 2.0 descriptors from `<linux/usb/midi-v2.h>`.
- Generic USB audio helpers and fallback MIDI 1.0 creation from `midi.h`.
- USB descriptor/control APIs and bulk/interrupt URB APIs.

## Integration Points
The file is called from the USB audio MIDI creation path via `midi2.h`. It shares `chip->num_rawmidis` with MIDI 1.0 and legacy rawmidi devices, adds MIDI 2.0 instances to `chip->midi_v2_list`, and falls back to the MIDI 1.0 helper for unsupported cases. UMP endpoints are exposed to ALSA userspace while optional legacy rawmidi views preserve compatibility.

## Risks
- The implementation assumes altsetting 1 is the MIDI 2.0 interface; unusual devices may fall back unnecessarily.
- GTB parsing and endpoint pairing depend on valid `baAssoGrpTrmBlkID` values.
- Input streams are started before UMP endpoint probing because duplex communication is needed; failures after that point must clean up live URBs.
- URB drain waits are bounded, so a broken USB state can still time out.
- Endian conversion must happen exactly once for UMP words in each direction.

## Test/Build Signals
Build signals require `CONFIG_SND_USB_AUDIO_MIDI_V2` and ALSA UMP support. Runtime signals include UMP rawmidi devices for MIDI 2.0 altsetting devices, correct UMP endpoint names and product IDs, parsed or GTB-created function blocks, optional legacy rawmidi attachment, stable suspend/resume, and fallback MIDI 1.0 rawmidi creation when the module option or descriptors require it.
